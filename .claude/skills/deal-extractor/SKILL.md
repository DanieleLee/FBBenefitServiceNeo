---
name: deal-extractor
description: 브랜드 자체 프로모션 및 제휴사(카드/통신사/간편결제/은행/멤버십) 혜택 페이지의 HTML을 Markdown으로 정제하고, SHA-256 해시로 중복을 차단한 뒤, KST 기준으로 [대상브랜드/제휴사·주최사/제휴유형/기간/조건/혜택]을 Pydantic 모델로 추출한다. 제휴 혜택·할인·프로모션 크롤링/추출/파싱 작업에 사용한다.
---

# Deal Extractor

파이프라인: **HTML → 정제 Markdown → SHA-256 중복 검사 → LLM 추출 → Pydantic 검증 → 저장**

## 1. HTML → Markdown 정제
- 제거: `script, style, noscript, iframe, svg, nav, header, footer, aside`, 쿠키/팝업/광고 배너, 공유 버튼, 관련 이벤트 목록.
- 유지: 제목, 본문, 표(`table`→Markdown 표), 목록, 유의사항/유의 문구(각주 포함), 기간·조건이 담긴 이미지의 `alt`.
- 이미지에만 조건이 있으면 추측하지 말고 `needs_review=True`로 표시한다.
- 공백 정규화: 연속 공백·빈 줄 축소, 전각 공백 → 일반 공백, 유니코드 NFC.
- 상대 URL은 페이지 URL 기준 절대 URL로 변환한다.

## 2. SHA-256 중복 차단
- 해시 대상은 **정제된 Markdown의 정규화본**이다(원본 HTML 아님). 정규화: 소문자 변환 없음, 공백 압축, 앞뒤 trim, 조회수·게시일 등 가변 문구 제거.
- `content_hash = sha256(normalized_md.encode("utf-8")).hexdigest()`
- 저장소에 `content_hash` UNIQUE 제약(또는 조회)을 두고, 이미 있으면 **LLM 호출 전에** 건너뛴다(비용 절감).
- 같은 `source_url`인데 해시가 다르면 "내용 변경"으로 보고 새 버전으로 저장하며 이전 레코드와 연결한다.

```python
import hashlib, re, unicodedata

def normalize_md(md: str) -> str:
    md = unicodedata.normalize("NFC", md).replace("\u3000", " ")
    md = re.sub(r"[ \t]+", " ", md)
    md = re.sub(r"\n{3,}", "\n\n", md)
    return md.strip()

def content_hash(md: str) -> str:
    return hashlib.sha256(normalize_md(md).encode("utf-8")).hexdigest()
```

## 3. 추출 스키마 (Pydantic v2)
```python
from datetime import datetime
from enum import Enum
from zoneinfo import ZoneInfo
from pydantic import BaseModel, Field, model_validator

KST = ZoneInfo("Asia/Seoul")

class PartnerType(str, Enum):
    SELF_BRAND = "브랜드자체"
    CARD = "카드"
    TELECOM = "통신사"
    PAY = "간편결제"
    BANK = "은행"
    MEMBERSHIP = "멤버십"
    OTHER = "기타"

class Deal(BaseModel):
    target_brand: str = Field(description="혜택을 받는 대상 브랜드(예: 매장/서비스명)")
    partner_name: str = Field(description="제휴사 또는 주최사. 브랜드 자체 행사면 브랜드명")
    partner_type: PartnerType
    start_at: datetime | None = Field(None, description="KST 시작 일시")
    end_at: datetime | None = Field(None, description="KST 종료 일시")
    conditions: list[str] = Field(default_factory=list, description="적용 조건(최소결제, 대상 카드, 횟수 제한 등)")
    benefit: str = Field(description="혜택 내용(할인율/금액/증정품)")
    source_url: str
    content_hash: str
    needs_review: bool = False

    @model_validator(mode="after")
    def _kst_and_order(self):
        for f in ("start_at", "end_at"):
            v = getattr(self, f)
            if v is not None:
                setattr(self, f, v.replace(tzinfo=KST) if v.tzinfo is None else v.astimezone(KST))
        if self.start_at and self.end_at and self.end_at < self.start_at:
            self.needs_review = True
        return self
```

## 4. 추출 규칙
- **필드는 정확히 6개**: 대상브랜드 / 제휴사·주최사 / 제휴유형 / 기간 / 조건 / 혜택.
- **기간(KST)**: 모든 시각은 Asia/Seoul 기준. 시간 표기가 없으면 시작 `00:00:00`, 종료 `23:59:59`. "소진 시 종료", "상시" 등은 `end_at=None` + 조건에 원문 기록.
- 연도 생략("12.1~12.31")은 페이지 게시일/현재 연도(KST)로 보완하되 모호하면 `needs_review=True`.
- **제휴유형 분류**: 카드(신용/체크 카드사), 통신사(SKT/KT/LGU+ 멤버십·요금제), 간편결제(네이버/카카오/토스페이 등), 은행(계좌/앱 연계), 멤버십(통합·브랜드 멤버십), 브랜드 자체(제휴 없이 브랜드 단독 행사). 복수 해당 시 주된 결제/제공 주체 하나를 고르고 나머지는 조건에 적는다.
- 하나의 페이지에 혜택이 여러 개면 **혜택별로 Deal 하나씩** 리스트로 반환한다.
- **원문에 없는 값은 만들지 않는다.** 불명확하면 `None`/빈 리스트 + `needs_review=True`.
- 혜택은 숫자·단위를 원문 그대로 보존한다(예: "최대 20% 할인, 1만원 한도").
- 조건은 항목별로 쪼개 한 줄씩 담는다(유의사항 포함).

## 5. 실패 처리
- Pydantic 검증 실패 시 오류 메시지를 포함해 1회만 재추출하고, 그래도 실패하면 원문 해시와 함께 `failed` 큐에 남긴다.
- 해시는 추출 성공 후에만 "처리 완료"로 확정해, 실패 건이 영구 차단되지 않게 한다.
