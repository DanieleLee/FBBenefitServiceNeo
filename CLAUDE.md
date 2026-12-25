# [1] 루트 규칙: /CLAUDE.md (공통 아키텍처 및 토큰 방어 지침)

# Project: 브랜드 자체 및 제휴 혜택(카드·통신사·페이·은행·멤버십) 알림 네이티브 앱

## 1. Directory Structure

- `apps/mobile`: Expo (Expo Router, TypeScript) 네이티브 앱 (iOS/Android/Web)
- `services/scraper`: Python (`uv`, Playwright, BS4, markdownify) 다채널 이벤트 크롤러 및 LLM 구조화 파서
- `supabase`: PostgreSQL 마이그레이션, RLS 정책 및 Edge Functions

## 2. Token Saving & Workflow Rules (필수 준수)

- **타겟 탐색**: 코드 수정 전 전체 디렉터리를 읽지 말고 `grep`이나 정확한 파일 경로로 필요한 파일만 읽을 것.
- **수정 범위 제한**: 요청받은 기능과 직접 관련된 파일만 수정하고, 무관한 리팩토링 금지.
- **작업 계획 승인**: 구현 전 항상 수정 대상 파일과 작업 계획(Plan)을 먼저 제시하고 사용자 승인을 받습니다.
- **커밋 규칙**: `docs/ROADMAP.md`의 M 단위(M0, M1, …) 작업이 끝날 때 커밋한다. 커밋 전에 변경 파일 목록과 커밋 메시지 초안을 제시하고 사용자 승인을 받은 뒤에만 커밋한다.
- **보안**: `.env` 파일, API 키, Supabase 토큰은 절대 코드에 하드코딩하거나 출력하지 않습니다.
