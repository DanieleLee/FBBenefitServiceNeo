# 브랜드·제휴 혜택 알림 앱 TRD (기술 요구사항 문서)

- 버전: v0.1 (Draft)
- 작성일: 2026-12-23 (KST)
- 기준 문서: `docs/PRD.md` v1.0 (Approved), `HANDOFF.md`, 루트·하위 `CLAUDE.md`
- 충돌 시 우선순위: **PRD(확정) > CLAUDE.md > HANDOFF**. 충돌 항목은 12장에 모았다.

---

## 1. 시스템 개요

```
[GitHub Actions cron 06:00/18:00 KST]
        │
        ▼
services/scraper (Python 3.13, uv)
  fetch(httpx | Playwright) → clean(BS4+markdownify) → sha256 → [중복이면 종료]
  → LLM 추출(Pydantic) → 브랜드·제휴사 매칭 → upsert events(is_approved=false)
        │  (service role)
        ▼
Supabase (Postgres + RLS, Auth, Edge Functions, pg_cron)
  ├─ 관리자 웹 ← 운영자 (승인 is_approved=true)
  ├─ pg_cron 00:05 KST 상태 갱신 / 08:55 발송 대상 계산 / 09:00 발송
  ├─ Edge Function: send-push, kakao-local-proxy
  └─ Expo Push API ──► 앱
        ▲
apps/mobile (Expo, Expo Router, TS) ── supabase-js (anon + 사용자 JWT)
  피드 / 설정 / 상세 / 근처 매장(프록시 경유) / 카카오맵 길찾기 딥링크
```

## 2. 기술 스택

| 계층 | 선택 | 근거 |
|---|---|---|
| 앱 | Expo ~58, React Native 0.88, Expo Router, TypeScript | 현재 `apps/mobile/package.json` 기준 |
| 앱 주요 모듈 | `expo-notifications`, `expo-location`, `expo-linking`, `expo-web-browser`, `@supabase/supabase-js`, `@sentry/react-native` | 이미 설치됨 |
| 백엔드 | Supabase (Postgres, Auth, Edge Functions(Deno), pg_cron, pg_net) | HANDOFF 2.1 |
| 수집 | Python ≥3.13, `uv`, httpx, BeautifulSoup4, markdownify, Playwright | `services/scraper/pyproject.toml` |
| LLM | Anthropic API, Haiku급 (`claude-haiku-5-5`), Pydantic 구조화 출력 | PRD P-9. `openai` 의존성은 `anthropic`으로 교체 완료 |
| 신호 감지 | 네이버 검색 API (하루 25,000회) | PRD P-15. 신호 전용 |
| 실행 | GitHub Actions cron (초기) → Cloud Run Jobs/VPS (확장) | HANDOFF 2.1 |
| 관리자 웹 | 간단한 자체 웹 (Next.js, Vercel 배포, Supabase Auth + RLS) | PRD P-8, HANDOFF 2.1 후속 계획. 12장 C-6 |
| 지도 | 카카오 로컬 API(Edge Function 프록시), 카카오맵 앱/웹 길찾기 링크 | PRD FR-011 |
| 모니터링 | Sentry(앱), Slack/텔레그램 웹훅(수집 장애) | `services/scraper/CLAUDE.md` |

## 3. 저장소 구조와 책임

| 경로 | 책임 |
|---|---|
| `apps/mobile` | 앱 UI, 구독 설정, 푸시 토큰 등록, 상세·매장 표시 |
| `services/scraper` | 수집, 정제, 해시, LLM 추출, 적재, 장애 알림 |
| `supabase/migrations` | 스키마, RLS, 함수, 트리거, cron 정의 |
| `supabase/functions` | `send-push`, `kakao-local-proxy`, `ingest-health` |
| `apps/admin` (신규) | 관리자 웹 |
| `docs` | PRD, TRD |

규칙: 스키마를 바꾸면 타입을 재생성한다. `npx supabase gen types typescript --local > ../apps/mobile/types/database.types.ts`

## 4. 데이터베이스

### 4.1 스키마 기준
스키마의 정본은 **PRD 8.1**이다. TRD는 아래 구현 사항만 추가한다.

- 마이그레이션은 `supabase/migrations/`에 번호순 SQL로 둔다. 순서: (1) 열거형·테이블, (2) 인덱스, (3) RLS, (4) 함수·트리거, (5) cron.
- 모든 테이블에 RLS를 켠다 (`supabase/CLAUDE.md`).
- **해시 두 종류를 구분한다.** (C-1)
  - 페이지 해시 `page_hash = sha256(정규화 Markdown)`: `ingest_sources.last_hash`에 저장하고 LLM 호출 전 스킵 판정에 쓴다.
  - 행 해시 `events.content_hash = sha256(page_hash + ":" + brand_key)`: 이벤트 행마다 하나이며 `TEXT UNIQUE`다. 한 페이지가 N개 브랜드 행으로 분리돼도 행마다 값이 달라 `supabase/CLAUDE.md`의 `content_hash UNIQUE` 규칙을 그대로 지킨다.
  - 공식 홈페이지 이벤트와 카드사 이벤트는 원문이 다르므로 해시도 달라 별도 행이 된다. 이것이 의도한 동작이다(혜택 브랜드는 같아도 주최사가 다름).
- **의미 중복 제거 키**: 같은 주최사의 같은 혜택은 `(brand_id, partner_id, start_date)`로 판별한다. 해시가 달라도(예: 네이버 신호에서 찾은 건과 공식 페이지 건) 키가 같으면 새 행을 만들지 않고 기존 행에 출처를 추가한다. `events`에 `unique (brand_id, partner_id, start_date) where status <> 'superseded'` 부분 유니크 인덱스를 둔다. 애매하면 `needs_review`로 검수자가 합친다 (HANDOFF 2.5).
- `partner_type` 값은 `brand_direct | card | telecom | pay | bank | membership`으로 통일한다.
- `updated_at`은 트리거로 갱신한다.

- **수신 동의(P-16)**: `user_consents(user_id, kind /* marketing_push */, agreed boolean, agreed_at timestamptz, withdrawn_at timestamptz)` 테이블을 추가한다(PK `user_id, kind`). `prepare_notifications`는 `agreed = true and withdrawn_at is null`인 사용자만 대상으로 한다. 본인 행만 읽기·쓰기 가능(RLS).

### 4.2 RLS 정책

| 테이블 | anon | authenticated | service role |
|---|---|---|---|
| brands, partners | 없음 | SELECT | 전체 |
| events | 없음 | SELECT where `is_approved and status in ('upcoming','active')` | 전체 |
| user_subscriptions | 없음 | `user_id = auth.uid()` SELECT/INSERT/DELETE | 전체 |
| push_tokens | 없음 | `user_id = auth.uid()` SELECT/INSERT/UPDATE/DELETE | 전체 |
| notification_logs, ingest_* | 없음 | 없음 | 전체 |

- 관리자: `auth.jwt() ->> 'role'` 대신 `admins(user_id)` 테이블을 두고 `is_admin()` 함수(SECURITY DEFINER)로 판정한다. 관리자는 `events`의 UPDATE와 비승인 행 SELECT가 가능하다. (신규 테이블, 12장 C-6)
- 승인 컬럼 보호: 일반 사용자는 `events`를 쓸 수 없다. 승인은 관리자 RPC `approve_event(event_id)`로만 하고, 이 함수가 `approved_at`, `approved_by`를 기록한다.

### 4.3 상태 갱신 (pg_cron)

| 작업 | 시각(KST) | 내용 |
|---|---|---|
| `refresh_event_status` | 매일 00:05 | `upcoming→active→ended` 전환 (PRD FR-006) |
| `prepare_notifications` | 매일 08:55 | 오늘 시작 이벤트의 발송 대상 계산 후 `notification_logs`에 `queued` 삽입 |
| `dispatch_push` | 매일 09:00 | `send-push` Edge Function을 `pg_net`으로 호출 |
| `retry_push` | 09:05~10:00, 5분 간격 | `failed` 아닌 `queued`·일시 오류 건 재시도 |

pg_cron은 UTC 기준이므로 KST 시각은 UTC로 환산해 등록한다 (00:05 KST = 15:05 UTC 전일, 08:55 KST = 23:55 UTC 전일, 09:00 KST = 00:00 UTC).

## 5. 수집 서비스 (`services/scraper`)

### 5.1 모듈 구성

```
src/scraper/
  config.py        # 환경 변수 로딩 (pydantic-settings), 키는 코드에 두지 않음
  sources.py       # ingest_sources 조회, 활성 소스 목록
  fetch.py         # httpx 우선, 본문이 비면 Playwright 재시도
  clean.py         # HTML → Markdown 정제, 정규화
  hashing.py       # SHA-256
  extract.py       # LLM 호출 + Pydantic 검증
  match.py         # brands/partners 별칭 매칭
  store.py         # events upsert, ingest_failures 기록
  notify.py        # Slack/텔레그램 웹훅
  main.py          # 파이프라인 오케스트레이션, CLI 진입점
```

정제·해시·추출 규칙은 `.claude/skills/deal-extractor/SKILL.md`를 따른다.

### 5.2 파이프라인 단계

0. 네이버 신호 단계(5.6)는 공식 소스 수집 앞에서 별도로 실행한다.
1. `ingest_sources`에서 `is_active` 소스를 읽는다.
2. 소스별 요청 사이 최소 2초 간격을 둔다 (NFR-009). robots.txt 허용 소스만 등록한다.
3. 수집: httpx → 본문이 비면 Playwright (`fetch_mode`로 고정 가능).
4. 정제: `script, style, noscript, iframe, svg, nav, header, footer, aside` 제거 → markdownify → 정규화.
5. `page_hash` 계산. `last_hash`와 같으면 `last_checked_at`만 갱신하고 종료 (LLM 호출 0회).
6. 이번 달 LLM 누적 비용이 $20 이상이면 추출을 건너뛰고 알림 (PRD P-9).
7. LLM 추출 → Pydantic 검증. 실패 시 오류 메시지를 붙여 1회 재시도, 다시 실패하면 `ingest_failures(validate)`.
8. 숫자 검증: 혜택 요약의 숫자가 정제 Markdown에 없으면 `needs_review=true`.
9. 브랜드·제휴사 매칭 (별칭 정규화). 실패 시 ID는 비우고 `needs_review=true`.
10. 브랜드별로 행 해시를 계산하고 의미 중복 키를 검사한 뒤 `events`를 upsert (`is_approved=false`, 같은 `group_id`). 승인본의 해시가 바뀐 경우 `supersedes_event_id`를 채운 새 행을 만든다.
11. 모든 단계가 성공한 뒤에만 `ingest_sources.last_hash`를 갱신한다.

### 5.3 추출 스키마

PRD FR-002 필드를 Pydantic v2로 구현한다. 날짜는 `date`(YYYY-MM-DD, KST), 제휴유형은 `PartnerType` 열거형, 조건은 `[{kind: grade|spend|payment, text}]`이다. LLM 출력은 페이지당 `deals: list[Deal]` 구조로 받는다.

### 5.4 LLM 호출

- 모델: `claude-haiku-5-5`. 페이지당 1회, 시스템 프롬프트와 스키마는 고정해 프롬프트 캐싱을 쓴다.
- 호출마다 API 응답의 입력·출력 토큰을 `llm_usage`(소스, 토큰, 추정 비용, 시각)에 기록한다. 월 누적 비용은 `토큰 × 설정 단가`로 계산하며, 단가는 설정 파일(`config.py`)에 두고 모델 공식 가격표로 확인해 갱신한다. (신규 테이블)
- 월 $20 상한에 도달하면 추출만 중단하고(수집·해시 비교는 계속) 웹훅으로 알린다. 운영자가 관리자 웹에서 상한을 올리면 재개한다. 중단 기간 중 건은 `ingest_failures(extract, reason=budget)`가 아니라 `pending_extract` 큐에 남겨 두었다가 재개 시 처리한다.
- 정제 Markdown 외에는 LLM에 보내지 않는다. 개인정보는 취급하지 않는다.

### 5.5 스케줄

- GitHub Actions cron: `0 21 * * *`(06:00 KST), `0 9 * * *`(18:00 KST). Actions는 UTC 기준이다.
- Playwright는 `playwright install --with-deps chromium` 단계를 워크플로에 포함하고 브라우저 캐시를 쓴다.
- 비밀 값은 GitHub Secrets에 둔다: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `ANTHROPIC_API_KEY`, `ALERT_WEBHOOK_URL`.

### 5.6 네이버 검색 API 신호 감지

원칙(HANDOFF 2.3, PRD P-15): 새 이벤트의 **존재 신호만** 감지한다.

1. 브랜드별로 `"{브랜드명} 이벤트"`, `"{브랜드명} 제휴 할인"` 두 템플릿으로 검색한다(브랜드 30개 × 2질의 × 하루 2회 = 120회) (하루 한도 25,000회 이내, 실행은 수집 cron과 같은 시각).
2. 결과에서 **제목과 링크, 질의, 감지 시각만** `signals` 테이블에 저장한다. 본문(description)은 저장하지 않는다.
3. 신호는 LLM에 넣지 않는다. 저장된 신호는 21일이 지나면 삭제한다 (pg_cron 일 1회).
4. 신호가 이미 있는 이벤트와 같은지 판별한다. 같은 브랜드의 알려진 공식 소스·제휴사 페이지에 대응하면 새 소스 후보로 `needs_review`에 올리고, 이미 수집된 이벤트면 무시한다 (중복 제거).
5. 공식 출처를 운영자가 확인해 `ingest_sources`로 등록하거나 직접 카드를 작성한다. 이때 참고 링크를 `events.source_url` 외 `reference_urls`에 남긴다.
6. 공식 출처가 확인되지 않은 신호는 이벤트로 승인하지 않는다 ("미확인"은 앱에 싣지 않는다).

`signals(id, brand_id, query, title, link, detected_at, status /* new|linked|dismissed */, linked_event_id)` 신규 테이블이며 service role과 관리자만 접근한다. 관리자 웹에는 신호 목록 화면을 둔다.

### 5.7 장애 알림
수집·파싱 실패, 소스 3회 연속 실패, 본문 길이 50% 미만 급감, LLM 비용 상한 도달 시 웹훅으로 즉시 알린다 (소스 URL, 단계, 오류 요약 포함, 비밀 값 제외).

## 6. Edge Functions

### 6.1 `send-push`
입력 없음(cron 호출). 처리:
1. `notification_logs`에서 `status='queued'`이고 `scheduled_for <= now()`인 건을 사용자별로 묶는다.
2. 사용자당 5건까지 개별 메시지, 초과분은 "외 N건의 혜택이 시작됩니다" 1건 (PRD P-12).
3. Expo Push API에 최대 100건씩 배치 전송한다.
4. 응답 티켓을 저장하고, 약 15분 뒤 영수증을 조회한다.
5. `DeviceNotRegistered`면 `push_tokens.is_active=false`. 일시 오류는 `attempts+1` 후 재시도 대상에 둔다. 10:00 KST까지 성공하지 못하면 `failed`.
6. `unique (event_id, user_id, push_token_id)`로 중복 발송을 막는다.

푸시 payload: `{ title, body, data: { eventId } }`. 묶음 메시지는 `data.route = "feed"`.

### 6.2 `kakao-local-proxy`
- 입력: `brandId`, `lat`, `lng`, `radius`(2000 또는 5000).
- 인증된 사용자만 호출 가능(JWT 검증). `brands.kakao_keyword`(없으면 `name`)로 키워드 검색을 호출한다.
- 키 `KAKAO_REST_API_KEY`는 Edge Function 시크릿에만 둔다.
- 응답은 이름, 주소, 거리, 좌표, 장소 URL만 돌려주고, 좌표는 저장하지 않는다 (NFR-006).
- 사용자당 분당 20회로 제한한다. 카카오 일일 쿼터 소진 시 429를 반환하고 앱은 안내 문구를 표시한다.

### 6.3 `ingest-health` (선택)
최근 24시간 소스별 성공 여부를 반환해 관리자 웹 대시보드에 표시한다.

## 7. 모바일 앱 (`apps/mobile`)

### 7.1 라우팅 (Expo Router)

```
src/app/
  _layout.tsx              # 세션 가드, Sentry 초기화
  (auth)/login.tsx
  (onboarding)/brands.tsx
  (onboarding)/partners.tsx
  (tabs)/_layout.tsx
  (tabs)/index.tsx         # 피드 (진행 중 / 오픈 예정)
  (tabs)/settings.tsx
  event/[id].tsx           # 상세, 근처 매장
```

현재 `index.tsx`, `explore.tsx` 템플릿은 위 구조로 교체한다.

### 7.2 상태·데이터
- 서버 상태는 TanStack Query로 캐시한다 (도입 시 12장 C-7 확인). 클라이언트 상태는 최소화한다.
- 모든 Supabase 쿼리는 `types/database.types.ts` 타입을 쓰고 `any`를 금지한다.
- 피드 쿼리: `events` + `brands` + `partners` 조인, `status`·`partner_type`·`brand_id` 필터, 커서 기반 페이지네이션(20건).
- "내 혜택" 배지: 클라이언트에서 `user_subscriptions`와 비교해 계산한다.

### 7.3 인증
- Supabase Auth OAuth: 카카오(Supabase 지원 제공자), Apple.
- 앱에서는 `expo-web-browser` 기반 인증 세션과 딥링크 스킴(`app.json`의 `scheme`)으로 콜백을 받는다.
- iOS는 Apple 로그인 사용 시 Sign in with Apple capability가 필요하다.
- 세션은 보안 저장소(`expo-secure-store`)에 보관한다 (도입 필요). 탈퇴는 RPC `delete_my_account()`가 사용자 데이터를 삭제한다.

### 7.4 푸시
- 온보딩에서 광고성 푸시 수신 동의를 별도 체크로 받아 `user_consents`에 저장한 뒤, 동의한 경우에만 OS 푸시 권한을 요청한다. 설정에서 철회하면 `agreed=false`, `withdrawn_at`을 기록한다.
- 푸시 권한 허용 후 `getExpoPushTokenAsync`로 토큰을 받아 `push_tokens`에 upsert한다. 앱 실행 시마다 `last_seen_at`을 갱신한다.
- Android는 알림 채널 `event-start`를 만든다.
- 알림 탭 처리: `data.eventId`면 `event/[id]`, 묶음이면 피드로 이동한다. 콜드 스타트는 `getLastNotificationResponseAsync`로 처리한다.
- 푸시는 실기기에서만 동작한다 (`expo-device`로 확인). EAS 빌드 시 FCM 자격 증명과 APNs 키를 설정한다.

### 7.5 위치·매장
- `expo-location`의 전경 권한만 쓴다. 거부 시 설정 이동 안내와 시/구 직접 선택으로 대체한다 (PRD FR-011).
- 매장은 `kakao-local-proxy`를 호출한다. 결과 0건이면 반경 5km로 1회 확장 검색을 제안한다.
- 길찾기: `kakaomap://route?...`로 열고, 열 수 없으면 `https://map.kakao.com/link/to/{이름},{lat},{lng}`로 대체한다.
- iOS는 `LSApplicationQueriesSchemes`에 `kakaomap`을 등록하고, Android는 `<queries>`에 카카오맵 패키지(`net.daum.android.map`)를 선언한다 (HANDOFF 2.7).

### 7.6 오류·모니터링
- 비동기 호출은 `try/catch`로 감싸고 Sentry로 보고한다. 개인정보(좌표, 토큰)는 이벤트에서 제외한다 (`beforeSend`).
- 오프라인·오류 상태는 재시도 버튼이 있는 화면으로 처리한다.

### 7.7 품질 게이트
수정 후 `npm run typecheck && npm run test`를 통과해야 한다 (`apps/mobile/CLAUDE.md`). 주요 훅과 화면은 `@testing-library/react-native`로 테스트한다.

## 8. 관리자 웹

- 인증: Supabase Auth 로그인 후 `admins` 테이블에 있는 사용자만 접근.
- 화면: 검수 큐(필터: `needs_review`, 변경 후보, 일반), 상세 비교(원문 URL 링크와 추출값 나란히), 수정 폼, 승인/반려(사유 필수), 소스 목록(최근 성공 시각, 오류), LLM 사용량.
- 승인은 `approve_event` RPC, 반려는 `reject_event(event_id, reason)` RPC를 호출한다. 직접 UPDATE는 허용하지 않는다.
- 승인 이후 숨김(되돌리기)도 RPC `unapprove_event`로 하고 변경 이력을 `event_audit`에 남긴다. (신규 테이블)
- 브랜드·제휴사 마스터(별칭 포함) 편집 화면을 둔다.

## 9. 보안·개인정보

| 항목 | 요구사항 |
|---|---|
| 비밀 값 | `.env`·키를 코드나 로그에 쓰지 않는다. 앱에는 anon 키와 URL만 포함 |
| service role | 수집기와 Edge Function에서만 사용. 앱·관리자 웹 브라우저에는 노출 금지 |
| RLS | 4.2의 표를 기준으로 하고 마이그레이션 테스트로 검증 |
| 위치 | 좌표를 서버에 저장·로깅하지 않는다 |
| 푸시 토큰 | 본인만 조회 가능. 탈퇴 시 삭제 |
| 광고성 푸시 | 온보딩 별도 동의 + 설정 철회, 동의 시각 저장 (PRD P-16). 야간(21:00~08:00) 제한을 고려하며 발송 시각 09:00은 제한 시간대 밖이다. 동의 문구와 적법성은 출시 전 법률 검토로 확정 (PRD T-2) |
| 수집 | 공식 출처만 수집한다. 네이버 블로그·카페는 직접 크롤링하지 않는다 (HANDOFF 2.3) |
| 의존성 | 락 파일을 커밋하고 정기적으로 취약점 점검 |

## 10. 테스트 전략

| 대상 | 방법 |
|---|---|
| 정제·해시 | 샘플 HTML 고정 파일로 `pytest` 단위 테스트, 정규화 후 해시 안정성 확인 |
| 추출 | LLM 응답을 목킹한 Pydantic 검증 테스트, 다중 브랜드·날짜 생략·상시 이벤트 케이스 |
| 파이프라인 | 로컬 Supabase에 대한 통합 테스트(중복 스킵, 변경 감지, 재검수 후보 생성) |
| RLS | SQL 테스트로 anon/일반/관리자 권한 매트릭스 검증 |
| 푸시 대상 쿼리 | 관심 브랜드 AND 보유 제휴사 조합별 케이스, 5건 초과 묶음 |
| 앱 | `npm run typecheck`, Jest + Testing Library, 권한 거부·0건·종료 이벤트 시나리오 |
| E2E | 실기기에서 푸시 수신 → 상세 → 길찾기 (수동 체크리스트) |

수집기 린트·타입: `uv run ruff check .`, `uv run mypy`, `uv run pytest`.

## 11. 배포 및 운영

| 환경 | 구성 |
|---|---|
| 로컬 | `supabase start`, 수집기 `uv run`, 앱 `npx expo start` |
| 운영 | Supabase 호스티드 프로젝트, GitHub Actions(수집), EAS Build(앱) |

- 마이그레이션: `supabase db push`, 배포 전 로컬에서 `supabase db reset`으로 검증.
- 앱 빌드: EAS Build, 푸시 자격 증명 설정, 스토어 제출은 6단계(M6) 이후.
- 관측: Sentry(앱), 수집 웹훅, 발송 성공률(G-2)은 `notification_logs` 집계로 확인.
- Supabase 요금제: 개발은 Free, 베타 시작 전(M6 이전) Pro로 전환한다. Free는 일일 백업이 없고 비활동 시 일시 정지될 수 있어 정시 푸시와 pg_cron을 운영하기에 부적합하다.
- 관리자 웹은 Vercel에 배포한다. 환경 변수는 Vercel 프로젝트 설정에 두고 service role 키는 넣지 않는다.

## 12. HANDOFF·CLAUDE.md와의 충돌 및 TRD의 처리

| # | 충돌 | TRD 처리 | 확인 필요 |
|---|---|---|---|
| C-1 | `supabase/CLAUDE.md`는 `content_hash`를 `TEXT UNIQUE`로 규정하는데, PRD는 한 페이지를 브랜드별 여러 행으로 분리한다. | **해결**: `events.content_hash`를 행 단위 해시(`sha256(page_hash:brand_key)`)로 정의해 규칙 변경 없이 UNIQUE 유지. 페이지 스킵은 `ingest_sources.last_hash`로 처리 | 없음 (확정) |
| C-2 | HANDOFF는 `events`↔`brands` 다대다(`event_brands`)를 "핵심"이라 했으나 PRD는 브랜드별 1행이다. | PRD 우선. `event_brands`는 만들지 않고 `group_id`로 묶는다 | 없음 |
| C-3 | HANDOFF 알림은 "승인 시 즉시 + 선착순 리마인드(`notify_at`)", PRD는 "시작일 09:00 고정". | PRD 우선. 즉시 발송과 `notify_at`은 MVP 제외 | 없음 |
| C-4 | `pyproject.toml`의 `openai` 의존성 vs PRD의 Haiku급(Anthropic). | **해결**: `openai` 제거, `anthropic` 추가 완료 | 없음 (확정) |
| C-5 | `apps/mobile/CLAUDE.md`는 앱이 카카오 로컬 API를 직접 호출하는 것처럼 읽히지만 PRD NFR-005는 키를 앱에 두지 않는다. | **해결**: Edge Function 프록시 경유로 확정하고 `apps/mobile/CLAUDE.md`에 반영 완료 | 없음 (확정) |
| C-6 | 관리자 웹 프레임워크 미정. | **확정**: Next.js (`apps/admin`) | 없음 |
| C-7 | PRD는 웹 사용자 서비스를 범위 밖으로, HANDOFF는 "웹 먼저 검증"을 목표로 했다. | **추후 고려**. 사용자용 웹은 MVP 제외, Expo Web은 개발 확인용 | 추후 |
| C-8 | HANDOFF의 네이버 검색 API 신호 감지가 PRD에 없었다. | **포함**: 5.6 (신호 전용, 본문 저장·LLM 입력 금지, 21일 삭제, 중복 제거) | 없음 (PRD P-15) |
| C-9 | HANDOFF 출처 수 10~20개 vs PRD 제휴사 15~20개. | 수집 소스는 5~10개로 시작해 10~20개까지 확대 | 없음 |
| C-10 | 테이블명 `issuers/sources/notifications` vs `partners/ingest_sources/notification_logs`. | PRD 이름 사용 | 없음 |
| C-11 | HANDOFF의 `benefit_type`, 앱 딥링크 필드, "앱 바로가기 카드". | **추후 고려**. MVP 제외 | 추후 |

## 13. 구현 순서 (PRD 10주 일정 대응)

| 단계 | 기술 작업 |
|---|---|
| M1 | 마이그레이션(테이블·RLS·RPC·cron), 카카오·Apple 로그인 연동, 타입 생성 |
| M2 | `fetch/clean/hash/extract/match/store` 구현, 소스 5~10개 등록, Actions cron, 장애 웹훅 |
| M3 | 관리자 웹(검수 큐, 승인/반려, 마스터 편집) |
| M4 | 앱 라우팅 교체, 온보딩, 피드, 설정, 상세 |
| M5 | `send-push`, `kakao-local-proxy`, 푸시 수신·딥링크, 길찾기 |
| M6 | 소스·브랜드 확대, 실기기 E2E, 베타 |

## 14. 미결 사항

| # | 항목 | 비고 |
|---|---|---|
| TT-4 | 카카오 로컬 API 일일 쿼터 수치 | 카카오 공식 문서 확인 후 확정. 사용자당 분당 20회는 확정 |
| TT-9 | LLM 토큰 단가 설정값 | 모델 공식 가격표 확인 후 `config.py`에 반영 |
| TT-6 | PRD 미결: 법률 검토(T-2), 디자인 시스템 시안(T-3), 웹·앱 바로가기 재논의(T-4), 출시 후 KPI 실측(T-1) | PRD 13장 |

해소된 항목: 착수일 2026-12-28과 일정(10주, 종료 2027-03-07), Supabase Pro 전환 기한(2027-02-21 이전, M5 내), 푸시 재시도 한도 확정, 수신 동의 방식(`user_consents`), 웹 선검증·앱 바로가기 카드 재논의 시점(MVP 베타 종료 후).
