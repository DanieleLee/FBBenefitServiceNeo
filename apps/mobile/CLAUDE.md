@AGENTS.md

# [4] 프론트엔드 규칙: /apps/mobile/CLAUDE.md (cd apps/mobile 후 실행 시 로드)

# Expo Mobile App Rules

- **라우팅 & 타입**: `Expo Router` 파일 기반 라우팅(`app/`)을 따르며, Supabase 쿼리는 `types/
database.types.ts` 타입을 엄격히 사용합니다(`any` 금지).
- **지도 & 주변 매장**: 별도 매장 DB를 구축하지 않고 이벤트의 **대상 브랜드**(제휴사가 아닌 실제 사용처 매장)와 현재 GPS
  좌표(`expo-location`)로 카카오 로컬 API(키워드 검색)를 조회하며, 길찾기는 **카카오맵 앱 링크(딥링크)**로 연결합니다.
  - **앱에서 카카오 REST API를 직접 호출하지 않습니다.** 키가 앱 번들에 노출되므로 Supabase Edge Function
    `kakao-local-proxy`(입력: `brandId`, `lat`, `lng`, `radius`)를 `supabase.functions.invoke`로 호출합니다.
  - 반경은 기본 2000m이며, 결과가 0건이면 5000m로 1회만 확장 검색을 제안합니다.
  - 위치 권한 거부 시 설정 이동 안내와 시/구 직접 선택으로 대체합니다. 좌표를 서버에 저장하거나 Sentry 이벤트에 넣지 않습니다.
  - 카카오맵 앱을 열 수 없으면 웹 길찾기 URL로 대체합니다.
- **모니터링 & 검증**: 비동기 호출에 `try-catch` 및 Sentry 로깅을 적용하고, 수정 후 `npm run typecheck && npm
run test`를 실행합니다.
