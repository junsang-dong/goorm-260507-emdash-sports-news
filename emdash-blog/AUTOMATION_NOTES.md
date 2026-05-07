## 2단계: AI 에이전트 기반 스포츠 뉴스 자동 배포 준비 메모

### 목표(요약)
- 외부 스포츠 뉴스 소스(예: RSS/API/크롤링)에서 데이터를 수집
- 요약/재작성/메타데이터(리그/팀/선수/태그) 추출을 거쳐
- EmDash에 **포스트를 자동 생성→발행(또는 예약 발행)** 하는 파이프라인 구축

---

## EmDash와의 결합 지점(로컬에서 검증된 인터페이스)

### 1) 콘텐츠 작성/발행 (CLI)
- **생성**: `npx emdash content create posts --url http://localhost:4323 --slug <slug> --data '<json>'`
- **발행**: `npx emdash content publish posts <id> --url http://localhost:4323`
- **예약**: `npx emdash content schedule posts <id> --at <datetime> --url http://localhost:4323` (필요 시)
- **검색 검증**: `npx emdash search "<query>" --url http://localhost:4323`

로컬에서는 `dev-bypass`가 동작해 별도 토큰 없이도 자동화 테스트가 쉬움.

### 2) 스키마/타입
- 타입 생성: `npx emdash types`
- 향후 스포츠 뉴스용 컬렉션(예: `sports_posts`)을 만들면, 필드 변화에 맞춰 타입 재생성이 가능.

---

## 자동 배포 파이프라인 권장 형태(초기)

### 데이터 모델(최소)
- posts의 `data`에 최소 포함:
  - `title`: 기사 제목(정제/번역 포함 가능)
  - `content`: 본문(요약 + 출처 + 원문 링크)
  - `excerpt`: 카드/리스트용 요약 1~2문장
- 추가를 권장하는 메타데이터(향후 확장):
  - `sourceUrl`, `sourceName`
  - `league`, `team`, `player` (taxonomy 또는 필드)
  - `publishedAtOriginal`, `language`, `region`
  - `topics/tags`(taxonomy)

### 플로우(예시)
1. 수집기: RSS/API에서 새 기사 감지(중복은 `sourceUrl`로 방지)
2. 전처리: 본문 정리(HTML → 텍스트), 중요 문장 추출
3. 생성: LLM으로 요약/헤드라인/태그 후보 생성(규칙 기반 + 모델 조합 권장)
4. 검증: 금칙어/중복/길이/출처 표기 등 정책 검사
5. 게시: `emdash content create` → (필요 시) `schedule` 또는 `publish`
6. 관측: 게시 성공 여부/에러 로깅 + 재시도

---

## 구현 팁(네트워크 이슈 고려)
- 외부 이미지 다운로드가 불안정하면, 초기에는 **이미지 필드/미디어 업로드를 생략**하고 텍스트 위주로 발행.
- seed 단계의 외부 미디어 다운로드 실패는 로컬 검증에 치명적이지 않았음(콘텐츠/스키마는 정상 적용).
- 장기적으로는:
  - 이미지 소스 저장(원본 URL) + 백그라운드 다운로드/업로드(성공 시 교체)
  - 또는 S3 호환 스토리지로 미디어 파이프라인 분리

---

## 다음 구현 후보(작게 시작)
- `scripts/publish_sports_news.ts` (또는 `python`) 같은 단일 스크립트로
  - 입력 JSON(수집 결과) → EmDash 포스트 발행까지 end-to-end 1회 실행
- 이후 cron/스케줄러(launchd, cron, GitHub Actions, Cloudflare Cron 등)로 주기 실행

