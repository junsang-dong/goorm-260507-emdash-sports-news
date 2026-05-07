## EmDash 로컬 기능 검증 결과

### 환경
- **프로젝트 경로**: `emdash-blog/`
- **플랫폼**: Node.js + SQLite
- **개발 서버**: Astro dev
- **DB 파일**: `emdash-blog/data.db`
- **로컬 URL(현재 실행 기준)**: `http://localhost:4323`

### 기동/접속
- **프론트 루트(`/`)**: 200 OK
- **관리자(`/ _emdash/admin`)**: 302 → `/_emdash/admin/setup` (초기 설정 플로우 정상)
- **API(`/ _emdash/api/*`)**: 정상 응답 (CLI로 콘텐츠 조작 확인)

### 콘텐츠 생성/발행/렌더링
- **테스트 포스트 생성(자동 published)**: 성공
  - slug: `cursor-smoke-test`
  - title: `Cursor Smoke Test`
- **프론트 홈에 노출 여부**: 확인(HTML에 제목 포함)
- **상세 페이지 노출 여부**: 확인(`/posts/cursor-smoke-test`)

### 검색/피드
- **검색(FTS)**: `emdash search "Cursor Smoke Test"` 결과에 해당 포스트 포함
- **RSS**: `GET /rss.xml` 200 OK

### 인증/세션(로컬)
- **CLI whoami**: `dev-bypass` 사용(로컬호스트에서 별도 토큰 없이 동작)

### 네트워크 이슈 메모
- `emdash seed` 실행 시 seed 내 외부 이미지(Unsplash) 다운로드가 DNS/네트워크 문제로 실패했지만,
  **콘텐츠 시드 자체는 적용되어 로컬 기능 검증에는 영향이 없었음**(Media만 일부 skip).

