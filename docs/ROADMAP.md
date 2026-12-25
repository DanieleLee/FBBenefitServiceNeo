# 브랜드·제휴 혜택 알림 앱 ROADMAP

- 기준 문서: `docs/PRD.md` v1.0, `docs/TRD.md` v0.1
- 기간: 10주 (2026-12-28 ~ 2027-03-07), 단계(M1~M6)는 일부 겹친다
- 사용법: 각 단계의 체크박스를 채우고, **완료 판정(DoD)** 항목을 전부 실행해 통과해야 다음 단계를 닫는다.

## 0. 전체 일정

| 단계 | 기간 | 핵심 산출물 | 선행 |
|---|---|---|---|
| M0 | 착수 전 | 사전 준비(계정·키·소스 검토) | - |
| M1 | 2026-12-28 ~ 2027-01-10 | DB 스키마·RLS·cron, 카카오·Apple 로그인 | M0 |
| M2 | 2027-01-04 ~ 01-24 | 수집→정제→해시→LLM 추출→적재 파이프라인 | M1(스키마) |
| M3 | 2027-01-18 ~ 01-31 | 관리자 웹(검수·재검수 큐), 디자인 시안 확정(T-3) | M1, M2 |
| M4 | 2027-01-25 ~ 02-14 | 앱 온보딩·피드·설정·상세 | M1, M3(승인 데이터) |
| M5 | 2027-02-08 ~ 02-21 | 푸시 배치, 매장 검색, 길찾기, Supabase Pro 전환 | M4 |
| M6 | 2027-02-22 ~ 03-07 | 시드 확대, 실기기 E2E, 베타, 법률 검토(T-2) | M5 |

---

## 1. 공통 검증 방법 (모든 단계에 적용)

"다 됐는지"는 아래 4단계로 확인한다. 하나라도 실패하면 그 단계는 미완료다.

| 층 | 확인 내용 | 명령 / 방법 |
|---|---|---|
| ① 정적 검사 | 타입·린트 | 앱: `cd apps/mobile && npm run typecheck`<br>수집기: `cd services/scraper && uv run ruff check . && uv run mypy` |
| ② 자동 테스트 | 단위·통합·RLS | 앱: `npm run test`<br>수집기: `uv run pytest`<br>DB: `supabase db reset && supabase test db` |
| ③ 기능 시나리오 | PRD의 Given/When/Then(FR-xxx)을 그대로 실행 | 각 단계의 "시나리오 검증" 표를 수동 또는 스크립트로 수행하고 결과를 기록 |
| ④ 수치 지표 | NFR·KPI 충족 | 단계별 DoD의 SQL 쿼리·측정 결과 |

운영 규칙

- 스키마를 바꾸면 타입을 재생성한다: `npx supabase gen types typescript --local > apps/mobile/types/database.types.ts`
- 단계 종료 시 이 파일의 체크박스를 갱신하고, 한 줄 결과(날짜, 통과/실패, 비고)를 "단계 종료 기록"에 남긴다.
- 실패한 항목은 같은 단계에서 해결하거나 PRD 13장 미결 사항 또는 아래 "위험·보류"에 옮긴다. 조용히 넘기지 않는다.
- 비밀 값(`.env`, 키, 토큰)은 어떤 기록에도 남기지 않는다.
- **커밋 규칙**: M 단위(M0, M1, …) 작업이 끝났을 때 커밋한다. 커밋 전에 반드시 사용자에게 변경 파일 목록과 커밋 메시지 초안을 보여 주고 **승인을 받은 뒤** 커밋한다. 승인 없이 커밋·푸시하지 않는다. 비밀 값이 든 파일(`.env` 등)은 커밋하지 않는다.
- 원격 저장소: `https://github.com/DanieleLee/FBBenefitServiceNeo.git`

---

## M0. 착수 전 준비 (2026-12-23 ~ 12-27)

- [ ] Supabase 프로젝트 생성 (Free), 로컬 `supabase start` 동작
- [ ] 카카오 개발자 앱 등록 (로그인, 로컬 API REST 키), Apple Developer 등록(Sign in with Apple, APNs 키)
- [ ] Anthropic API 키, 알림 웹훅(Slack/텔레그램) 준비
- [ ] 네이버 검색 API: 네이버 클라우드 플랫폼 NAVER API HUB에서 Application 등록, **웹문서 + 뉴스** 두 API만 선택 (신청 화면에서 일일 한도·요금·약관의 제목·링크 저장 허용 여부 확인)
  - 블로그·카페는 제외. 블로그는 이벤트를 놓치는 경우가 많다고 확인되면 추후 추가를 검토한다 (카페는 제외 유지)
- [ ] GitHub Secrets 등록: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `ANTHROPIC_API_KEY`, `ALERT_WEBHOOK_URL`
- [ ] 수집 후보 소스 5~10개 선정, 각각 robots.txt·약관 확인 결과 기록 (NFR-009)
- [ ] 초기 브랜드 20~30개, 제휴사 15~20개 목록 초안

**DoD**
- `supabase status`가 로컬 스택을 보여준다.
- 소스 목록 문서에 소스별 "robots/약관 허용 여부"가 전부 채워져 있고, 금지 소스는 0개다.
- 키가 저장소에 없음을 확인: `git grep -nE "sk-|service_role|SUPABASE_SERVICE"` 결과에 실제 값이 없다. (저장소가 git이 아니면 `grep -rnE`로 대체)

---

## M1. 데이터 기반과 로그인 (1~2주)

**작업**
- [ ] 마이그레이션 번호순 작성: 열거형·테이블 → 인덱스 → RLS → 함수·트리거 → cron (TRD 4.1)
- [ ] PRD 8.1 테이블 + 추가 테이블: `user_consents`, `admins`, `signals`, `llm_usage`, `event_audit`
- [ ] `events.content_hash` 행 해시 UNIQUE, `(brand_id, partner_id, start_date)` 부분 유니크 인덱스 (TRD 4.1)
- [ ] RPC: `approve_event`, `reject_event`, `unapprove_event`, `delete_my_account`, `is_admin()`
- [ ] pg_cron: `refresh_event_status`(00:05 KST), `prepare_notifications`(08:55), `dispatch_push`(09:00), `retry_push`, 신호 21일 삭제. UTC 환산 확인
- [ ] 카카오·Apple 로그인(Supabase Auth), 딥링크 스킴, `expo-secure-store` 세션 보관
- [ ] 타입 생성, 시드 SQL(브랜드·제휴사 마스터와 별칭)

**DoD (완료 판정)**

| 확인 | 방법 | 통과 기준 |
|---|---|---|
| 마이그레이션 재현성 | `supabase db reset` | 오류 없이 끝남 |
| 전 테이블 RLS | `select relname from pg_class c join pg_namespace n on n.oid=c.relnamespace where n.nspname='public' and c.relkind='r' and not c.relrowsecurity;` | 0행 (NFR-004) |
| 권한 매트릭스 | `supabase test db` (anon / 일반 / 관리자 / service role) | TRD 4.2 표와 일치, 전부 통과 |
| FR-004 보호 | 일반 사용자 JWT로 `is_approved=false` 행 SELECT | 0행. 직접 UPDATE는 거부 |
| 상태 전환 | 시작·종료일이 다른 샘플 행에 `select refresh_event_status();` | upcoming/active/ended가 FR-006대로 전환 |
| cron 등록 | `select jobname, schedule from cron.job;` | 4종 + 삭제 작업이 UTC로 등록됨 |
| 로그인 | 실기기/에뮬레이터에서 카카오·Apple 로그인 → `select * from auth.users` | 사용자 생성, 앱 재시작 후 세션 유지 |
| 탈퇴 | `delete_my_account()` 호출 | 해당 사용자의 구독·토큰·알림 로그·동의 삭제 (FR-012) |
| 타입 | `npm run typecheck` | 통과 |

---

## M2. 수집·추출 파이프라인 (2~4주)

**작업**
- [ ] `config / sources / fetch / clean / hashing / extract / match / store / notify / main` 구현 (TRD 5.1)
- [ ] httpx → 본문 비면 Playwright 1회 재시도, 소스 간 2초 간격, 4xx/5xx 15분 간격 3회 재시도 (PRD 10.1)
- [ ] page_hash 스킵(LLM 0회), 행 해시, 의미 중복 키 처리, 승인본 변경 시 `supersedes_event_id` 후보 생성
- [ ] Pydantic 추출, 1회 재시도, `ingest_failures` 기록, 숫자 원문 검증, 날짜·유형 예외 처리 (PRD 10.3)
- [ ] LLM 사용량 기록 `llm_usage`, 월 $20 상한 시 추출 중단과 `pending_extract` 큐
- [ ] 네이버 신호 감지(`signals`, 본문 미저장) (TRD 5.6)
- [ ] GitHub Actions cron(06:00/18:00 KST = `0 21`, `0 9` UTC), 장애 웹훅
- [ ] 소스 5~10개 등록

**DoD**

| 확인 | 방법 | 통과 기준 |
|---|---|---|
| 정적·단위 | `uv run ruff check . && uv run mypy && uv run pytest` | 전부 통과 |
| 해시 안정성 | 같은 HTML을 두 번 정제 | `page_hash` 동일. 게시일·조회수만 바뀐 HTML도 동일 |
| FR-001 중복 | 같은 소스를 연속 2회 실행 후 `llm_usage` 건수 비교 | 2회차 LLM 호출 0회, `last_checked_at`만 갱신 |
| FR-002 다중 브랜드 | 브랜드 N개가 든 샘플 페이지 | `events` N행, 같은 `group_id`, 전부 `is_approved=false` |
| 환각 방지 | 원문에 없는 숫자가 든 목킹 응답 | `needs_review=true` |
| 실패 처리 | 스키마 위반 응답 2회 | `ingest_failures(validate)` 1건, `events` 적재 없음, `last_hash` 미갱신 (PRD 10.2) |
| FR-005 | 승인된 행의 원문을 바꿔 재실행 | 새 후보 생성(`supersedes_event_id` 채움), 기존 승인본은 그대로 노출 |
| 비용 상한 | `llm_usage` 합계를 상한 이상으로 시딩 후 실행 | 추출 중단, 웹훅 발송, 수집·해시 비교는 계속 |
| 신호 | 네이버 샘플 응답 | `signals`에 제목·링크만 저장(description 컬럼 없음), LLM 호출 0회 |
| 스케줄 | Actions 수동 실행(`workflow_dispatch`) | 성공, 소스 5개 이상에서 `last_checked_at` 갱신 |
| 장애 알림 | 존재하지 않는 URL 소스 3회 연속 실패 | 웹훅 수신 (비밀 값 미포함) |
| 수치 | `select count(*) from events;` | 실제 소스로 후보 20건 이상 적재 |

---

## M3. 관리자 웹과 검수 (4~5주)

**작업**
- [ ] `apps/admin` (Next.js, Vercel) 생성, Supabase Auth + `admins` 판정
- [ ] 검수 큐(needs_review → 변경 후보 → 일반 순), 원문 URL과 추출값 나란히 보기, 수정 폼
- [ ] 승인/반려(사유 필수)/승인 취소 RPC 연결, `event_audit` 기록
- [ ] 브랜드·제휴사 마스터와 별칭 편집, 신호 목록, 소스 목록·LLM 사용량, 상한 조정
- [ ] 디자인 시스템 시안 확정 (`frontend-design` 스킬, T-3, 기한 2027-01-31)

**DoD**

| 확인 | 방법 | 통과 기준 |
|---|---|---|
| 접근 제어 | 일반 계정·비로그인으로 관리자 URL 접근 | 거부 |
| FR-004 승인 | 후보 승인 | `is_approved=true`, `approved_at`, `approved_by` 기록 |
| 승인 차단 | `needs_review=true`이고 필수 필드가 빈 후보 승인 시도 | 거부 |
| 반려 | 사유 없이 반려 | 거부. 반려 후 같은 해시 재적재 안 됨 (PRD 10.4-4) |
| 재검수 | 변경 후보 승인 | 기존 행 `status='superseded'`, 새 행 노출 |
| 승인 취소 | `unapprove_event` | 앱 쿼리에서 즉시 사라짐, `event_audit` 기록 |
| service role 노출 | 관리자 웹 빌드 산출물·환경 변수 검사 | service role 키 없음 |
| 운영 수치(G-5) | 샘플 20건 검수 | 수집→승인 중앙값 24시간 이내로 처리 가능함을 확인 |
| 디자인 | 시안 산출물 존재 | 색상·타이포 확정, T-3 해소 표시 |

---

## M4. 모바일 앱 핵심 화면 (5~7주)

**작업**
- [ ] 템플릿 `index/explore` 제거, 라우팅 구조 교체 (TRD 7.1)
- [ ] 로그인 가드, 온보딩(브랜드 → 제휴사 → 푸시 동의·권한), 광고성 푸시 동의 `user_consents` 저장
- [ ] 피드(진행 중/오픈 예정 탭, 필터 시트, 커서 페이지네이션 20건, 빈·오류·pull-to-refresh 상태, "내 혜택" 배지·정렬)
- [ ] 내 설정(구독 편집, 알림 on/off와 동의 철회, 로그아웃, 탈퇴)
- [ ] 이벤트 상세(혜택·기간·조건·제휴사·원문 링크, 종료/숨김 안내 화면)
- [ ] Sentry 초기화와 `beforeSend` 개인정보 제거

**DoD**

| 확인 | 방법 | 통과 기준 |
|---|---|---|
| 정적·테스트 | `npm run typecheck && npm run test` | 통과 |
| FR-007 | 승인 데이터 30건 이상으로 탭·필터·정렬 | 승인 행만 표시, 정렬 규칙 일치, 0건이면 빈 상태와 초기화 버튼 |
| FR-008 | 기기 A에서 구독 저장 후 기기 B 로그인 | 동일하게 표시 |
| FR-010 | 숨김/종료 이벤트 id로 진입 | "종료된 혜택입니다" 화면 |
| 동의 | 동의 해제 상태로 온보딩 완료 | 푸시 권한 요청 안 함, `user_consents.agreed=false` |
| 철회 | 설정에서 철회 | `withdrawn_at` 기록 |
| 미승인 노출 | 앱 JWT로 `events` 조회 | `is_approved=false` 행 0건 |
| NFR-001 | 피드 첫 화면 20건 응답 시간 10회 측정 | p95 1.5초 이내 |
| 접근성 | 터치 영역·텍스트 배지 점검 | 44pt 이상, 색상만으로 상태 구분하지 않음 |
| `any` 금지 | `grep -rn ": any" apps/mobile/src` | 0건 |

---

## M5. 푸시·매장·길찾기 (7~8주)

**작업**
- [ ] `send-push`: 사용자별 묶음(5건 + "외 N건"), 100건 배치, 티켓·영수증, `DeviceNotRegistered` 처리, 재시도·10시 `failed`
- [ ] `prepare_notifications` 대상 쿼리(수신 동의 AND 관심 브랜드 AND (자체 혜택 OR 보유 제휴사))
- [ ] 앱 토큰 등록, Android 채널 `event-start`, 알림 탭 딥링크(콜드 스타트 포함)
- [ ] `kakao-local-proxy`(JWT 검증, 분당 20회 제한, 좌표 미저장), 앱 매장 섹션(2km → 5km 확장, 권한 거부 시 시/구 선택)
- [ ] 카카오맵 길찾기(앱 스킴 → 웹 대체), iOS `LSApplicationQueriesSchemes`, Android `<queries>`
- [ ] **Supabase Pro 전환 (2027-02-21까지)**
- [ ] EAS 빌드(개발 빌드), FCM·APNs 자격 증명

**DoD**

| 확인 | 방법 | 통과 기준 |
|---|---|---|
| 대상 쿼리 | SQL 테스트: 구독 조합별(관심만/제휴사만/둘 다/미동의/자체 혜택) | P-3, FR-009와 일치 |
| 중복 방지 | `send-push` 2회 호출 | 같은 (event, user, token)에 `sent` 중복 없음 |
| 묶음 | 한 사용자에 당일 이벤트 7건 | 개별 5건 + "외 2건" 1건, 묶음 탭 시 진행 중 피드 이동 |
| 지난 시작일 | 시작일이 어제인데 오늘 승인된 행 | 푸시 대상 제외 |
| 토큰 정리 | `DeviceNotRegistered` 모의 응답 | `is_active=false` |
| 재시도 | 일시 오류 모의 | 최대 3회 백오프, 10:00 후 `failed` |
| 실기기 푸시 | 테스트 시작일 이벤트로 09:00 배치 | 수신, 탭 시 해당 상세(앱 종료 상태 포함) |
| G-2 | `select count(*) filter (where status='sent')::float / count(*) from notification_logs where scheduled_for::date = current_date;` | 99% 이상, 발송 시각이 09:00 ± 5분 |
| FR-011 | 프록시 호출 | 거리순 15건 이내, 좌표가 DB·로그에 없음, 키 앱에 없음(`grep -rn KAKAO_REST apps/mobile`) |
| 0건/거부 | 위치 거부, 매장 0건 | 설정 안내·시/구 선택, 5km 확장 버튼 1회 |
| 길찾기 | 카카오맵 설치/미설치 기기 | 앱 길찾기 / 웹 길찾기로 대체 |
| NFR-002 | 상세 진입 후 매장 표시 시간 | p95 3초 이내 |
| 요금제 | Supabase 대시보드 | Pro 활성, 일일 백업 확인 |

---

## M6. 시드 확대·베타 (9~10주)

**작업**
- [ ] 브랜드 20~30개, 제휴사 15~20개, 수집 소스 10~20개로 확대
- [ ] 실기기 E2E(Android·iOS): 로그인 → 온보딩 → 푸시 수신 → 상세 → 길찾기
- [ ] 법률 검토(T-2) 반영: 수신 동의 문구
- [ ] Sentry·웹훅·발송 성공률 관측 점검, 베타 사용자 모집·배포(TestFlight/내부 테스트)
- [ ] 베타 종료 후 T-4(웹 선검증, 앱 바로가기 카드) 재논의 일정 확정

**DoD**

| 확인 | 방법 | 통과 기준 |
|---|---|---|
| 시드 규모 | `select count(*) from brands where is_active; select count(*) from partners where is_active;` | 20~30 / 15~20 |
| E2E 체크리스트 | 실기기 수동, 기기·OS별 결과표 작성 | 전 항목 통과 |
| 연속 운영 | 7일 연속 수집 + 푸시 로그 | 수집 실패 소스 알림 처리됨, G-2 달성 |
| 비용 | `llm_usage` 월 합계 | $20 이하 |
| 오류 신고율(G-1) | 베타 신고 건수 / 승인 이벤트 수 | 2% 미만 |
| 법률 | 검토 결과 기록 | 동의 문구 확정, T-2 해소 |
| 보안 최종 | RLS 0행 쿼리, 키 grep, 의존성 점검(`npm audit`, `uv pip list --outdated`) | 이슈 없음 또는 기록됨 |
| 출시 준비 | 스토어 제출 체크 | 출시 판단 회의 기록 |

---

## 위험·보류

| 항목 | 내용 | 확인 시점 |
|---|---|---|
| 검수 1인 병목 | 소규모 시드로 시작, 큐 우선순위 적용 | M3 이후 매주 |
| 사이트 구조 변경 | 본문 50% 미만 급감 알림 | 상시 |
| TT-4 카카오 일일 쿼터 | 공식 문서 확인 후 확정 | M5 시작 전 |
| TT-9 LLM 토큰 단가 | 공식 가격표로 `config.py` 반영 | M2 |
| T-1 G-3·G-4 목표값 | 출시 후 4주 실측 | 출시 + 4주 |

## 단계 종료 기록

| 단계 | 종료일 | 결과 | 비고 |
|---|---|---|---|
| M0 | | | |
| M1 | | | |
| M2 | | | |
| M3 | | | |
| M4 | | | |
| M5 | | | |
| M6 | | | |
