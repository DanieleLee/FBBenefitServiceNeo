# [2] 백엔드/DB 규칙: /supabase/CLAUDE.md

# Supabase Backend & Schema Rules

- **RLS 필수**: 모든 테이블에 Row Level Security(RLS)를 활성화합니다.
- **검수 데이터 격리**: `events` 테이블의 앱 클라이언트 `SELECT` 정책은 `is_approved = true`인 레코드만 허용합니다.
- **제휴 스키마 및 중복 방지**: `events` 테이블에는 원문 해시 `content_hash` (TEXT UNIQUE), 제휴 유형
  `partner_type` (brand_direct | card | telecom | pay | bank | membership), 제휴사명 `partner_name` 컬럼을
  유지합니다.
- **타입 동기화**: 스키마 변경 후 반드시 아래 명령어로 프론트엔드 타입을 갱신하세요:
  `npx supabase gen types typescript --local > ../apps/mobile/types/database.types.ts`

# [3] 크롤러 규칙: /services/scraper/CLAUDE.md (cd services/scraper 후 실행 시 로드)

# Python Scraper & LLM Extraction Rules

- **실행 환경**: 패키지 및 스크립트 실행은 반드시 `uv run`을 사용합니다 (예: `uv run pytest`, `uv run ruff
check .`).
- **HTML 정제 파이프라인**: `BeautifulSoup`으로 `<script>`, `<style>`, `<header>`, `<footer>`, `<nav>`,
  `<svg>` 태그 제거 후 `markdownify`로 변환한 텍스트만 LLM에 전달합니다.
- **해시 중복 차단**: 정제 텍스트의 `SHA-256` 해시가 Supabase `events.content_hash`에 존재하면 LLM 호출 없이 스킵합
  니다.
- **구조화 추출 및 적재**: `Pydantic` 스키마(대상브랜드, 제휴유형, 제휴사·주최사, 기간, 조건, 혜택) + 경량 모델로 추출 후
  `is_approved = false` 상태로 `upsert`합니다.
- **장애 알림**: 크롤링 또는 파싱 실패 시 즉시 Slack/텔레그램 웹훅으로 에러 로그를 전송합니다.
