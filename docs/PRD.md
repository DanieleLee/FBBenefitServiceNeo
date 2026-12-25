# 브랜드·제휴 혜택 알림 앱 PRD

- 버전: v1.0
- 작성일: 2026-12-23 (KST)
- 상태: Approved (2026-12-23 확정)
- 기술 기반: Expo(Expo Router, TS) / Supabase(PostgreSQL, Auth, Edge Functions) / Python 수집기(`services/scraper`)

---

## 1. 배경 및 문제 정의

브랜드 자체 이벤트와 제휴사(카드, 통신사, 간편결제, 은행, 멤버십)의 제휴 혜택은 각 사이트에 흩어져 있고, 기간·조건이 제각각이라 사용자가 놓치기 쉽다. 본 앱은 공식 페이지를 수집해 구조화하고, 사람이 검수·승인한 혜택만 사용자에게 노출한다. 혜택 시작일 오전 9시(KST)에 푸시를 보내고, 상세 화면에서 주변 대상 매장까지 연결한다.

## 2. 목표 및 성공지표

| ID | 지표 | 목표 |
|---|---|---|
| G-1 | 승인 이벤트 중 정보 오류 신고 비율 | 2% 미만 |
| G-2 | 시작일 오전 9시 푸시 발송 성공률 | 99% 이상, 9시±5분 이내 발송 |
| G-3 | 푸시 → 상세 진입률 | 출시 후 4주 실측 후 확정 |
| G-4 | 상세 → 길찾기 링크 클릭률 | 출시 후 4주 실측 후 확정 |
| G-5 | 수집 후 승인까지 소요 시간 | 중앙값 24시간 이내 |

## 3. 사용자 및 시나리오

- **일반 사용자**: 특정 브랜드를 자주 이용하고 카드·통신사·페이·멤버십을 보유한 사람.
- **운영자(검수자)**: 초기 1명. 관리자 웹 또는 Supabase Studio에서 검수한다.

시나리오

1. 사용자가 로그인하고 관심 브랜드와 보유 제휴사를 고른다.
2. 시작일 오전 9시에 "관심 브랜드 + 보유 제휴사" 조건에 맞는 혜택 푸시를 받는다.
3. 푸시를 눌러 상세를 보고, 주변 2km 내 매장을 확인한 뒤 카카오맵 길찾기로 이동한다.

## 4. 범위

**Must (MVP)**
- 수집 → Markdown 정제 → 해시 중복 차단 → LLM 구조화 → `is_approved=false` 적재
- 네이버 검색 API 신호 감지 (신호 전용: 본문 저장·LLM 입력 금지, 공식 출처 확인 후 카드 작성, 중복 제거 후 한 행으로 적재)
- 검수·승인, 재검수 큐, 간단한 자체 관리자 웹 (원문과 추출값 나란히 보기, 수정, 승인/반려)
- 피드(진행 중 / 오픈 예정), 브랜드별·제휴유형별 필터
- 관심 브랜드 및 보유 제휴사 설정
- 시작일 오전 9시(KST) Expo Push
- 상세 화면, 반경 2km 매장 목록, 카카오맵 길찾기
- 소셜 로그인

**Nice**
- 종료 임박 알림, 알림 조건(시각, 유형) 개인화
- 매장 지도 뷰
- 등급·실적 조건 기반 개인화 필터

**Out of scope (MVP)**
- 혜택 직접 신청, 결제 연동
- 사용자 제보·UGC
- 등급 단위 자동 필터링 (조건은 원문 표시만)
- 웹 사용자 서비스 (Expo Web은 개발·검수 보조용). 웹 선검증은 추후 고려
- 관련 앱 바로가기 카드(딥링크). 추후 고려

**초기 출시 규모**: 브랜드 20~30개, 제휴사 15~20개, 검수 인력 1명.

## 5. 확정된 정책 (인터뷰 결과)

| # | 주제 | 결정 |
|---|---|---|
| P-1 | 한 페이지에 여러 브랜드 혜택이 묶임 | 브랜드별로 `events` 1행씩 분리. 같은 `source_url`과 `group_id`를 공유 |
| P-2 | 보유 수단·멤버십 필터 | 제휴사 단위 매칭. 등급·실적 조건은 원문 표시만 하고 필터링하지 않음 |
| P-3 | 푸시 대상 | 관심 브랜드 AND (자체 혜택이거나 보유 제휴사가 일치) |
| P-4 | 승인 후 원문 변경, 종료 | 해시 변경 시 재검수 큐에 새 후보로 적재. 재승인 전까지 기존 승인본 노출. 종료일이 지나면 자동 `ended` 처리하고 피드에서 숨김 |
| P-5 | 사용자 식별 | 소셜 로그인 필수 (Supabase Auth) |
| P-16 | 광고성 푸시 수신 동의 | 온보딩에서 푸시 권한 요청 전에 별도 동의 체크를 받고 동의 시각을 저장한다. 설정에서 언제든 철회할 수 있으며, 철회하거나 미동의한 사용자에게는 푸시를 보내지 않는다. 문구와 적법성은 출시 전 법률 검토로 확정(T-2) |
| P-15 | 네이버 검색 API | 공식 홈페이지와 함께 수집 대상에 포함하되 신호 감지 전용. 같은 (브랜드, 제휴사, 시작일) 혜택은 한 행으로 합친다 |
| P-6 | GPS 거부 또는 매장 0건 | 설정 이동 안내와 지역 직접 선택(시/구)을 제공하고, 0건이면 반경 5km로 1회 확장 검색을 제안 |
| P-7 | 로그인 제공자 | 카카오, Apple |
| P-8 | 검수 도구 | 간단한 자체 관리자 웹 (Supabase Studio는 보조) |
| P-9 | LLM | Haiku급 경량 모델, 월 $20 이하. 상한 도달 시 추출을 중단하고 운영자에게 알림 |
| P-10 | 수집 주기 | 하루 2회 (06:00, 18:00 KST) |
| P-11 | 오류 정정 푸시 | 하지 않음. 이벤트만 숨기고 상세 진입 시 안내 화면 표시 |
| P-12 | 알림 빈도 | 오전 9시 고정. 사용자당 하루 최대 5건을 개별 발송하고, 초과분은 "외 N건" 1건으로 묶어 발송 |
| P-13 | KPI | 제안값 확정 (G-3, G-4는 출시 후 4주 실측 후 확정) |
| P-14 | 푸시 재시도 | 일시 오류 시 최대 3회 지수 백오프, 오전 10시까지 실패하면 `failed`로 기록 |

## 6. 기능 요구사항

### FR-001 수집 및 정제 (P0)
`services/scraper`가 브랜드 및 제휴사 이벤트 페이지를 수집한다 (httpx, BS4, Playwright). 스크립트, 스타일, 내비게이션, 푸터 등을 제거한 Markdown으로 정제하고 SHA-256 해시를 계산한다. 정제 규칙은 `deal-extractor` 스킬을 따른다.

- Given 같은 `source_url`의 정제 Markdown 해시가 `ingest_sources.last_hash`와 같을 때, When 수집이 실행되면, Then LLM을 호출하지 않고 `last_checked_at`만 갱신한다.
- Given 해시가 다를 때, When 수집이 실행되면, Then 추출 단계로 넘긴다.
- 수집은 하루 2회(06:00, 18:00 KST) 실행한다.
- Given 정적 수집(httpx)으로 본문이 비어 있을 때, When 재시도하면, Then Playwright로 한 번 더 시도한다.

### FR-002 LLM 구조화 추출 (P0)
경량 LLM API와 Pydantic으로 다음 필드를 추출한다: 대상 브랜드, 제휴 유형(자체/카드/통신사/간편결제/은행/멤버십), 제휴사·주최사, 시작일/종료일(YYYY-MM-DD, KST), 참여 조건(등급/실적/결제수단), 혜택 요약, 원문 URL.

- Given 한 페이지에 N개 브랜드의 혜택이 있을 때, When 추출하면, Then 브랜드별 N개 레코드를 같은 `group_id`로 만든다.
- Given Pydantic 검증이 실패할 때, When 오류 메시지를 붙여 1회 재시도해도 실패하면, Then `ingest_failures`에 기록하고 `events`에는 적재하지 않는다.
- Given 원문에 없는 필드가 있을 때, When 추출하면, Then 값을 만들어 내지 않고 `null`과 `needs_review=true`로 적재한다.
- Given 추출이 성공하면, Then 모든 신규 레코드는 `is_approved=false`로 적재된다.

### FR-003 브랜드·제휴사 매칭 (P0)
추출된 브랜드명과 제휴사명은 `brands.aliases`, `partners.aliases`로 정규화해 매칭한다.

- Given 별칭에 일치하는 항목이 있을 때, Then 기존 `brand_id`/`partner_id`를 연결한다.
- Given 일치하는 항목이 없을 때, Then 이벤트를 `needs_review=true`로 적재하고 `brand_id`는 비워 둔다. 신규 브랜드·제휴사는 운영자가 확정한다.

### FR-004 검수·승인 (P0)
운영자는 관리자 웹 또는 Supabase Studio에서 후보를 원문과 나란히 비교해 수정, 승인, 반려한다.

- Given 후보가 `is_approved=false`일 때, When 운영자가 승인하면, Then `is_approved=true`, `approved_at`, `approved_by`가 기록된다.
- Given `needs_review=true` 후보일 때, Then 필수 필드(브랜드, 제휴사, 기간, 혜택)가 채워지기 전에는 승인할 수 없다.
- Given 승인 전 후보일 때, Then 앱 API와 RLS에서 절대 조회되지 않는다.

### FR-005 변경 감지·재검수 (P0)
- Given 승인된 이벤트의 원문 해시가 바뀌었을 때, When 수집이 재실행되면, Then 새 후보(`supersedes_event_id`=기존 이벤트)를 `is_approved=false`로 만든다. 기존 승인본은 계속 노출된다.
- Given 새 후보가 승인되면, Then 기존 이벤트는 `status='superseded'`가 되어 숨겨지고 새 이벤트가 노출된다.
- Given 변경 후보에서 종료일이 연장되었을 때, Then 기존 푸시는 재발송하지 않는다.

### FR-006 상태 자동 전환 (P0)
- Given 오늘(KST)이 시작일 전일 때, Then 상태는 `upcoming`이다.
- Given 시작일 ≤ 오늘 ≤ 종료일일 때, Then 상태는 `active`다.
- Given 오늘이 종료일 다음 날부터일 때, Then 상태는 `ended`이며 피드에서 숨긴다. `pg_cron`이 매일 00:05 KST에 갱신한다.
- Given 종료일이 `null`(상시)일 때, Then `active`를 유지하고 `needs_review`로 표시해 30일마다 재확인한다.

### FR-007 메인 피드 (P0)
'진행 중'과 '오픈 예정' 탭을 제공하고, 브랜드별·제휴유형별 필터(자체/카드/통신사/페이/은행/멤버십)를 제공한다.

- Given 사용자가 보유 제휴사를 설정했을 때, When 피드를 열면, Then 해당 제휴사와 자체 혜택이 상단에 정렬되고 "내 혜택" 배지가 붙는다. 그 외 혜택도 노출된다.
- Given 필터를 선택했을 때, Then 선택한 조건에 맞는 승인 이벤트만 표시한다.
- Given 결과가 0건일 때, Then 빈 상태 안내와 필터 초기화 버튼을 표시한다.
- 정렬: 진행 중은 종료일 임박순, 오픈 예정은 시작일 빠른순. 페이지 크기 20, 무한 스크롤.

### FR-008 관심 브랜드·보유 제휴사 설정 (P0)
- Given 로그인한 사용자가 브랜드를 관심 등록하거나 제휴사를 보유 설정하면, Then `user_subscriptions`에 저장되고 다른 기기에서도 동일하게 보인다.
- Given 보유 제휴사를 하나도 설정하지 않았을 때, Then 푸시는 자체 혜택에만 발송된다.

### FR-009 푸시 발송 (P0)
시작일 오전 9시(KST)에 Edge Function이 발송 대상을 계산하고 Expo Push API로 보낸다.

- Given 사용자가 광고성 푸시 수신에 동의하지 않았거나 철회했을 때, Then 어떤 이벤트도 발송하지 않는다.
- Given 이벤트가 승인되어 있고 시작일이 오늘(KST)일 때, When 09:00 KST 배치가 돌면, Then 수신 동의 사용자 중 관심 브랜드 AND (자체 혜택이거나 보유 제휴사 일치) 사용자의 모든 `push_tokens`로 발송한다.
- Given 같은 (event_id, user_id)에 이미 `sent` 로그가 있을 때, Then 중복 발송하지 않는다.
- Given 한 사용자의 당일 대상 이벤트가 5건을 넘을 때, Then 5건은 개별 푸시로, 나머지는 "외 N건의 혜택이 시작됩니다" 1건으로 묶어 보낸다. 묶음 푸시를 누르면 '진행 중' 피드로 이동한다.
- Given 시작일이 이미 지난 후에 승인되었을 때, Then 푸시를 보내지 않는다. (오픈 예정 피드에는 이미 노출 가능)
- Given Expo가 `DeviceNotRegistered`를 반환하면, Then 해당 토큰을 비활성화한다.
- Given 일시적 오류일 때, Then 최대 3회 지수 백오프로 재시도하고, 오전 10시(KST)까지 성공하지 못하면 `failed`로 기록한다.

### FR-010 이벤트 상세 (P0)
혜택 요약, 기간, 참여 조건 목록, 제휴사, 원문 URL(외부 브라우저)을 표시한다. 푸시 또는 피드 클릭으로 진입한다.

- Given 푸시 알림을 눌렀을 때, Then 앱이 `event_id`의 상세로 딥링크 이동한다. 종료되었거나 숨겨진 이벤트이면 "종료된 혜택입니다" 화면을 보여 준다.

### FR-011 주변 매장·길찾기 (P0)
상세 진입 시 현재 좌표 반경 2km 내 대상 브랜드 매장을 카카오 로컬 API(키워드 검색, x/y/radius=2000)로 조회한다.

- Given 위치 권한이 허용되었을 때, Then 거리순 상위 15개 매장(이름, 주소, 거리)을 표시한다.
- Given 매장을 눌렀을 때, Then 카카오맵 앱 길찾기로 이동한다. 앱이 없으면 웹 길찾기 URL로 대체한다.
- Given 권한이 거부되었을 때, Then 설정 이동 안내와 시/구 직접 선택을 제공한다. 선택한 지역 중심 좌표로 조회한다.
- Given 2km 내 결과가 0건일 때, Then "반경 5km로 다시 검색" 버튼을 제공하고 누르면 1회 확장 검색한다.
- 카카오 REST API 키는 앱에 포함하지 않고 Edge Function 프록시를 통해 호출한다.

### FR-012 로그인 (P0)
소셜 로그인(Supabase Auth)을 필수로 하며 제공자는 카카오와 Apple이다. 로그인 후 푸시 권한을 요청하고 토큰을 등록한다.

- Given 로그인하지 않은 사용자가 앱을 열면, Then 로그인 화면만 보여 준다.
- Given 사용자가 회원 탈퇴를 요청하면, Then 구독, 토큰, 알림 로그가 삭제된다.

## 7. 비기능 요구사항

| ID | 구분 | 요구사항 | 우선순위 |
|---|---|---|---|
| NFR-001 | 성능 | 피드 첫 화면 응답 p95 1.5초 이내 (20건) | P1 |
| NFR-002 | 성능 | 상세 진입 후 매장 목록 표시 p95 3초 이내 | P1 |
| NFR-003 | 정확도 | 모든 날짜는 KST 기준으로 저장·비교. DB는 `date` 타입 사용 | P0 |
| NFR-004 | 보안 | 모든 테이블에 RLS 적용. 앱은 `is_approved=true`인 이벤트만 조회 가능. 운영 쓰기는 service role 또는 admin 역할만 가능 | P0 |
| NFR-005 | 보안 | LLM, 카카오, Expo 키는 서버 측에서만 보관. 앱에 포함 금지 | P0 |
| NFR-006 | 개인정보 | 위치 좌표는 서버에 저장하지 않음 (지역 직접 선택 시 시/구 코드만 저장 가능) | P0 |
| NFR-007 | 운영 | 수집 소스별 성공/실패, 추출 실패율, 발송 성공률을 로그와 Sentry로 확인 가능 | P1 |
| NFR-008 | 비용 | 해시 동일 시 LLM 호출 0회. 월 LLM 비용 상한 $20, 도달 시 추출 중단 후 운영자 알림 | P1 |
| NFR-009 | 준법 | 수집은 robots.txt와 약관을 확인한 소스만 대상. 요청 간 최소 2초 간격 | P0 |

## 8. 데이터 및 연동

### 8.1 Supabase 스키마

```sql
-- 열거형
create type partner_type as enum ('brand_direct','card','telecom','pay','bank','membership');
create type event_status as enum ('upcoming','active','ended','superseded');
create type notify_status as enum ('queued','sent','failed','skipped');

-- 브랜드
create table brands (
  id uuid primary key default gen_random_uuid(),
  name text not null unique,
  aliases text[] not null default '{}',
  kakao_keyword text,                -- 매장 검색 키워드 (기본: name)
  logo_url text,
  is_active boolean not null default true,
  created_at timestamptz not null default now()
);

-- 제휴사 (자체 혜택용 'brand_direct' 항목 포함 가능)
create table partners (
  id uuid primary key default gen_random_uuid(),
  name text not null unique,
  type partner_type not null,        -- 'brand_direct'는 브랜드 자체 혜택용
  aliases text[] not null default '{}',
  logo_url text,
  is_active boolean not null default true,
  created_at timestamptz not null default now()
);

-- 수집 소스
create table ingest_sources (
  id uuid primary key default gen_random_uuid(),
  url text not null unique,
  partner_id uuid references partners(id),
  brand_id uuid references brands(id),
  fetch_mode text not null default 'httpx' check (fetch_mode in ('httpx','playwright')),
  last_hash char(64),
  last_checked_at timestamptz,
  is_active boolean not null default true
);

-- 이벤트 (브랜드별 1행)
create table events (
  id uuid primary key default gen_random_uuid(),
  group_id uuid not null,                         -- 같은 페이지에서 분리된 행끼리 공유
  brand_id uuid references brands(id),
  partner_id uuid references partners(id),
  partner_type partner_type not null,
  partner_name text,                              -- 원문에서 추출한 제휴사·주최사명 (매칭 전 원본 보존)
  title text,
  benefit_summary text not null,
  conditions jsonb not null default '[]',         -- [{"kind":"grade|spend|payment","text":"..."}]
  start_date date,                                -- KST
  end_date date,                                  -- KST, null=상시
  source_url text not null,
  content_hash char(64) not null,                 -- 정제 Markdown SHA-256
  status event_status not null default 'upcoming',
  is_approved boolean not null default false,
  needs_review boolean not null default false,
  review_note text,
  supersedes_event_id uuid references events(id),
  approved_at timestamptz,
  approved_by uuid references auth.users(id),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  unique (source_url, brand_id, content_hash),
  check (end_date is null or start_date is null or end_date >= start_date)
);
create index events_feed_idx on events (is_approved, status, start_date, end_date);
create index events_brand_idx on events (brand_id) where is_approved;

-- 사용자 구독 (관심 브랜드 / 보유 제휴사)
create table user_subscriptions (
  user_id uuid not null references auth.users(id) on delete cascade,
  kind text not null check (kind in ('brand','partner')),
  brand_id uuid references brands(id) on delete cascade,
  partner_id uuid references partners(id) on delete cascade,
  created_at timestamptz not null default now(),
  check ((kind='brand' and brand_id is not null and partner_id is null)
      or (kind='partner' and partner_id is not null and brand_id is null))
);
create unique index user_sub_brand_uq on user_subscriptions (user_id, brand_id) where kind='brand';
create unique index user_sub_partner_uq on user_subscriptions (user_id, partner_id) where kind='partner';

-- 푸시 토큰
create table push_tokens (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  expo_token text not null unique,
  platform text not null check (platform in ('ios','android')),
  is_active boolean not null default true,
  last_seen_at timestamptz not null default now()
);

-- 알림 로그
create table notification_logs (
  id uuid primary key default gen_random_uuid(),
  event_id uuid not null references events(id) on delete cascade,
  user_id uuid not null references auth.users(id) on delete cascade,
  push_token_id uuid references push_tokens(id) on delete set null,
  status notify_status not null default 'queued',
  expo_ticket_id text,
  error text,
  attempts int not null default 0,
  scheduled_for timestamptz not null,
  sent_at timestamptz,
  unique (event_id, user_id, push_token_id)
);

-- 수집·추출 실패 기록
create table ingest_failures (
  id uuid primary key default gen_random_uuid(),
  source_id uuid references ingest_sources(id),
  stage text not null check (stage in ('fetch','clean','extract','validate')),
  content_hash char(64),
  error text not null,
  created_at timestamptz not null default now()
);
```

**RLS 요약**
- `brands`, `partners`: 로그인 사용자 읽기 전용.
- `events`: 로그인 사용자는 `is_approved = true and status in ('upcoming','active')`만 조회.
- `user_subscriptions`, `push_tokens`: `user_id = auth.uid()`인 행만 읽기·쓰기.
- `notification_logs`, `ingest_*`: 앱 접근 불가 (service role 전용).

**발송 대상 쿼리 (개념)**
```sql
select s_b.user_id, e.id as event_id
from events e
join user_subscriptions s_b on s_b.kind='brand' and s_b.brand_id = e.brand_id
where e.is_approved and e.start_date = (now() at time zone 'Asia/Seoul')::date
  and (e.partner_type = 'brand_direct'
       or exists (select 1 from user_subscriptions s_p
                  where s_p.user_id = s_b.user_id and s_p.kind='partner'
                    and s_p.partner_id = e.partner_id));
```

### 8.2 외부 연동

| 대상 | 용도 | 비고 |
|---|---|---|
| 경량 LLM API | 구조화 추출 | Haiku급, 월 $20 이하 |
| Expo Push API | 푸시 발송 | 티켓·영수증 확인 필요 |
| 카카오 로컬 API | 매장 검색 | Edge Function 프록시 |
| 카카오맵 앱 스킴/웹 URL | 길찾기 | 미설치 시 웹 대체 |
| Supabase Auth / pg_cron / Edge Functions | 인증 / 스케줄 / 서버 로직 | |

## 9. 모바일 화면 흐름 및 UI 명세

### 9.1 흐름

```
[로그인] → [온보딩: 관심 브랜드] → [온보딩: 보유 제휴사] → [푸시 권한] → [메인 피드]
[메인 피드] ⇄ [필터 시트]
[메인 피드] → [이벤트 상세] → (카카오맵 길찾기 / 원문 URL)
[푸시 알림] → [이벤트 상세]
[탭: 피드 | 내 설정]   [내 설정] → 관심 브랜드 / 보유 제휴사 / 알림 / 로그아웃·탈퇴
```

### 9.2 화면 명세

| 화면 | 구성 | 상태 처리 |
|---|---|---|
| 로그인 | 로고, 소셜 로그인 버튼 | 실패 시 토스트와 재시도 |
| 온보딩 브랜드 | 검색창, 브랜드 그리드(로고+이름), 최소 1개 선택 시 "다음" 활성화 | 로딩 스켈레톤 |
| 온보딩 제휴사 | 유형별 섹션(카드/통신사/페이/은행/멤버십) 칩 다중 선택, "건너뛰기" 허용 | 건너뛰면 자체 혜택만 알림 |
| 메인 피드 | 상단 탭(진행 중/오픈 예정), 필터 칩(브랜드, 유형), 카드 목록 | 빈 상태, 오류 시 재시도, pull-to-refresh |
| 이벤트 카드 | 브랜드 로고, 혜택 요약(최대 2줄), 제휴사 배지, 기간/D-day, "내 혜택" 배지 | |
| 이벤트 상세 | 혜택 요약, 기간, 조건 목록, 제휴사, 원문 링크, 근처 매장 섹션 | 종료·삭제 시 안내 화면 |
| 근처 매장 섹션 | 매장 리스트(이름, 주소, 거리, 길찾기 버튼) | 권한 거부 / 0건 / 오류 별 안내 (FR-011) |
| 내 설정 | 관심 브랜드, 보유 제휴사 편집, 알림 on/off, 로그아웃, 탈퇴 | |

### 9.3 UI 원칙
- 접근성: 터치 영역 최소 44pt, 색상만으로 상태 구분하지 않음 (텍스트 배지 병행).
- 날짜는 `YYYY.MM.DD`로 표시하고 D-day를 병기한다.
- 외부 링크(원문, 길찾기)는 외부 앱 또는 인앱 브라우저로 연다.
- 디자인 시스템 세부(색상, 타이포)는 TBD.

## 10. 크롤링·AI 예외 처리 및 관리자 검수 정책

### 10.1 수집 예외

| 상황 | 처리 |
|---|---|
| HTTP 4xx/5xx, 타임아웃 | 15분 간격 최대 3회 재시도 후 `ingest_failures(fetch)` 기록. 연속 3회 실패 소스는 운영자 알림 |
| 본문이 비어 있음 (JS 렌더링) | Playwright로 1회 재시도, 실패 시 기록 |
| 이미지로만 된 혜택 | 추출하지 않고 `needs_review` 후보로 만들어 운영자가 수동 입력 |
| 로그인·봇 차단 | 해당 소스 비활성화, 운영자 확인 |
| 페이지 구조 변경 (본문 길이 급감) | 이전 대비 50% 미만이면 해시 갱신 보류 및 알림 |
| robots.txt/약관 금지 | 소스 등록 금지 |

### 10.2 해시 중복
정제 Markdown을 정규화한 뒤 SHA-256으로 비교한다. 게시일, 조회수 등 가변 문구는 해시 전에 제거한다. 해시는 추출이 성공한 뒤에만 `last_hash`에 확정해, 실패 건이 영구 차단되지 않게 한다.

### 10.3 AI 추출 예외

| 상황 | 처리 |
|---|---|
| 스키마 검증 실패 | 오류 포함 재시도 1회 → 실패 시 `ingest_failures(validate)` |
| 날짜 연도 생략 | 게시일 또는 현재 연도(KST)로 보완하되 `needs_review=true` |
| 종료일 < 시작일, 날짜 불명 | 적재하되 `needs_review=true`, 승인 불가 |
| 시간 표기("~23:59") | 날짜만 저장 (종료일 당일 포함) |
| 제휴 유형 불명확 | 결제 주체 기준 하나만 선택하고 나머지는 조건에 기록 |
| 브랜드·제휴사 매칭 실패 | `brand_id`/`partner_id`를 비우고 `needs_review=true` |
| 혜택 내용 환각 의심 (원문에 없는 숫자) | 추출 후 혜택 요약 속 숫자가 원문 Markdown에 존재하는지 검사하고, 없으면 `needs_review=true` |

### 10.4 관리자 검수 정책
1. 검수 큐는 `needs_review=true`, 변경 후보(`supersedes_event_id` 있음), 일반 후보 순으로 노출한다.
2. 운영자는 원문 URL을 열어 대조하고, 필드를 수정한 뒤 승인 또는 반려(사유 필수)한다.
3. 승인 직후 시작일이 오늘이면 푸시는 발송하지 않는다 (FR-009).
4. 반려된 후보는 같은 해시로 재적재하지 않는다.
5. 승인 후 오류가 발견되면 `is_approved=false`로 되돌려 즉시 숨긴다. 이미 보낸 푸시는 취소할 수 없으며 정정 푸시는 보내지 않는다. 대신 상세 진입 시 "정정되었거나 종료된 혜택" 안내를 보여 준다.
6. 감사: 승인자와 시각을 항상 기록한다.

## 11. 제약 및 리스크

| 리스크 | 영향 | 대응 |
|---|---|---|
| 사이트 약관·저작권 | 수집 중단 가능 | 소스별 robots/약관 확인, 요약만 저장하고 원문 링크 제공 |
| LLM 환각 | 잘못된 혜택 노출 | 사람 승인 필수, 숫자 원문 검증 |
| 사이트 구조 변경 | 수집 실패 | 실패 알림, 구조 급변 감지 |
| iOS 정책 | 소셜 로그인 제공 시 Apple 로그인 등 동등한 옵션 요구 | 카카오와 Apple을 함께 제공 (P-7) |
| 푸시 시각 정밀도 | 9시 정각 대량 발송 지연 | 8:55 대상 계산, 9:00 발송, 배치 분할 |
| 검수 병목 (1인) | 노출 지연 | 소규모 시드, 우선순위 큐 |
| 위치 정보 | 개인정보 이슈 | 좌표 서버 미저장 (NFR-006) |

## 12. 일정 및 마일스톤

총 10주. 시작일은 TBD이며 주차 단위로만 관리한다. 주차 배정은 제안값이다.

| 단계 | 주차 | 내용 |
|---|---|---|
| M1 | 1~2주 (2026-12-28 ~ 2027-01-10) | Supabase 스키마, RLS, 카카오·Apple 로그인 |
| M2 | 2~4주 (2027-01-04 ~ 01-24) | 수집·정제·해시·추출 파이프라인, 소스 5~10개 |
| M3 | 4~5주 (2027-01-18 ~ 01-31) | 자체 관리자 웹 (검수·재검수 큐). 디자인 시스템 시안은 M3 종료 전 확정 |
| M4 | 5~7주 (2027-01-25 ~ 02-14) | 앱 피드, 설정, 상세 |
| M5 | 7~8주 (2027-02-08 ~ 02-21) | 푸시 배치, 매장 검색, 길찾기. Supabase Pro 전환(2027-02-21까지) |
| M6 | 9~10주 (2027-02-22 ~ 03-07) | 시드 확대(브랜드 20~30개, 제휴사 15~20개), 베타 |

착수일은 2026-12-28(월)로 확정했다. 주차는 월~일 기준이며 일부 단계는 겹친다.

## 13. 미결 사항

| # | 항목 | 담당 | 기한 |
|---|---|---|---|
| T-1 | G-3, G-4 목표값 (출시 후 4주 실측 후 확정) | TBD | 출시 후 4주 |
| T-2 | 광고성 푸시 수신 동의 문구와 법적 적합성 (정보통신망법) 법률 검토 | TBD | 출시 전 |
| T-3 | 디자인 시스템 시안 확정 (`frontend-design` 스킬로 작성, 색상·타이포) | TBD | M3 종료 전 (2027-01-31) |
| T-4 | 웹 선검증, 앱 바로가기 카드 재논의 | TBD | MVP 베타 종료 후 |

해소된 항목: KPI(P-13), 로그인 제공자(P-7), 관리자 웹(P-8), LLM 방침(P-9), 수집 주기(P-10), 정정 푸시(P-11), 알림 빈도(P-12), 일정 10주·착수일 2026-12-28, 푸시 재시도 한도(P-14 확정), 수신 동의 방식(P-16).

## 부록 A. 용어집

- **제휴유형**: 자체 / 카드 / 통신사 / 간편결제 / 은행 / 멤버십
- **group_id**: 한 원문 페이지에서 브랜드별로 분리된 이벤트 행을 묶는 키
- **재검수 큐**: 승인본의 원문이 바뀌었을 때 생성되는 신규 후보 목록
- **진행 중 / 오픈 예정**: 각각 `active` / `upcoming`

## 부록 B. 인터뷰 기록 요약

| 질문 | 답변 |
|---|---|
| 다중 브랜드 페이지 분리 | 브랜드별 1행 |
| 보유 수단 필터 | 제휴사 단위 매칭 |
| 푸시 대상 | 관심 브랜드 AND 보유 제휴사(자체 혜택 포함) |
| 변경·종료 처리 | 재검수 큐 + 구버전 유지 |
| 사용자 식별 | 소셜 로그인 필수 |
| GPS 거부·0건 | 안내 + 대안(지역 선택, 5km 확장) |
| 출시 범위 | 소규모 시드 |
| 로그인 제공자 | 카카오, Apple |
| 검수 도구 | 간단한 자체 관리자 웹 |
| LLM | Haiku급, 월 $20 이하 |
| 수집 주기 | 하루 2회 |
| 정정 푸시 | 하지 않음 |
| 알림 빈도 | 오전 9시 고정, 하루 최대 5건 후 묶음 |
| KPI | 제안값 확정 |
| 일정 | 10주 |
