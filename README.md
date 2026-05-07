## goorm-260507-emdash-sports-news

로컬 환경에서 **EmDash 기반 블로그 포스팅 시스템(Node.js + SQLite)** 을 구축하고, 핵심 CMS 기능(관리자/콘텐츠 발행/검색/RSS)이 정상 동작함을 검증한 프로젝트입니다.

### 구성
- **EmDash 블로그 템플릿 프로젝트**: `emdash-blog/`
- **검증 결과 문서**
  - `emdash-blog/LOCAL_VERIFICATION.md`: 로컬 기능 검증 체크리스트/결과
  - `emdash-blog/AUTOMATION_NOTES.md`: 2단계(스포츠 뉴스 자동 배포) 설계 메모

### 로컬 실행 방법
사전 요구사항: Node.js / npm

```bash
cd emdash-blog
npm install --legacy-peer-deps
npm run bootstrap
npm run dev
```

정상 기동 후 접속:
- **사이트**: `http://localhost:4321/` (이미 사용 중이면 4322/4323…로 자동 변경될 수 있음)
- **관리자**: `http://localhost:4321/_emdash/admin`

### 확인된 동작(요약)
- 관리자 라우트 및 API 응답
- 포스트 생성/발행 후 프론트(홈/상세) 반영
- 검색(FTS) 동작 (`emdash search`)
- RSS 피드 (`/rss.xml`) 응답

### 다음 단계(스포츠 뉴스 자동 배포)
스포츠 뉴스 수집→요약/메타데이터 추출→EmDash에 자동 생성/발행(또는 예약 발행)까지의 파이프라인 연결 포인트는 `emdash-blog/AUTOMATION_NOTES.md`에 정리했습니다.

### 참고
- EmDash: [emdash-cms/emdash](https://github.com/emdash-cms/emdash)
