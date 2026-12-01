# DEVELOPMENT_GUIDE — Windows / Linux / Codex CLI

## 1. 작업 환경

개발 PC는 Windows 네이티브(PowerShell), Windows + WSL2, Linux 중 어느 환경이어도 된다. **같은 Git 저장소와 pnpm-lock.yaml을 사용하되 `node_modules`는 각 PC에서 따로 설치**한다. CI는 Linux 기반 GitHub Actions로 검증한다.

- Node.js는 **24.22.2**로 고정한다. `.nvmrc`와 루트 `package.json`의 `engines.node`를 함께 관리한다.
- pnpm은 **10.34.6**으로 고정한다. 루트 `package.json`의 `packageManager`와 `engines.pnpm`을 함께 관리한다.
- `pnpm-workspace.yaml`에서 `engineStrict`, `packageManagerStrict`, `packageManagerStrictVersion`을 활성화한다. pnpm의 자동 버전 전환은 비활성화하여 설치 시 버전 불일치를 오류로 처리한다. 버전 관리 도구에서 올바른 버전을 먼저 선택한다.
- `.gitattributes` 등으로 LF 줄바꿈과 파일 대소문자 일관성을 유지한다.
- Windows에서 동작하지 않는 `rm -rf`, `export KEY=...` 같은 셸 종속 package script를 피한다. Node.js 기반 스크립트를 우선하거나 필요한 경우 크로스 플랫폼 도구를 사용한다.
- WSL 사용 시 가능하면 리포지토리를 Linux 파일시스템(`~/projects/devflowops`)에 둔다.
- 낮은 사양의 노트북이라면 Windows 네이티브 개발로도 충분하며 Docker/브라우저를 항상 켜 둘 필요는 없다.

## 2. Codex CLI 프로젝트 컨텍스트

- 프로젝트 **루트**에서 Codex CLI를 실행한다. `AGENTS.md`를 읽고 `docs/`의 나머지 문서도 참고하도록 요청한다.
- 각 PC/서버의 Codex 설치 및 ChatGPT 계정 로그인은 별도로 관리한다. 사용자 홈의 인증 상태를 Git으로 동기화하지 않는다.
- ChatGPT 웹 대화 기록이 Codex CLI 세션에 그대로 이어지는 것은 아니다. 여기의 문서가 작업 컨텍스트다.
- 대화 중 실제로 합의한 설계가 바뀌면 `docs/DECISIONS.md`와 관련 문서를 업데이트한다.

## 3. 새 환경 설치 및 현재 명령

Linux/WSL에서 nvm을 사용한다면 저장소 루트에서 실행한다.

```bash
nvm install
nvm use
```

Windows 네이티브에서 nvm-windows를 사용한다면 PowerShell에서 버전을 명시한다. `.nvmrc` 자동 적용을 가정하지 않는다.

```powershell
nvm install 24.22.2
nvm use 24.22.2
```

다른 버전 관리 도구를 사용해도 동일한 Node 버전을 선택한다. 이후 아래 명령은 PowerShell과 Linux/WSL에서 공통으로 사용한다. Node 버전을 새로 설치하면 pnpm도 해당 환경에서 준비해야 할 수 있다.

```bash
npm install --global pnpm@10.34.6
node --version
pnpm --version
pnpm install --frozen-lockfile
pnpm dev
```

버전 출력은 각각 `v24.22.2`, `10.34.6`이어야 한다. `node_modules`는 Windows와 WSL/Linux 사이에 공유하거나 복사하지 않는다. 같은 소스와 lockfile로 각 환경에서 설치하며, esbuild/Rollup/Turbo의 바이너리는 OS와 CPU에 맞게 설치된다.

Linux/WSL에서 기존 `PNPM_HOME` 경로의 pnpm이 먼저 선택되어 버전이 다르게 표시된다면, `nvm use` 후 현재 Node에 설치한 전역 도구 경로를 우선한다. 현재 터미널에만 적용되며 새 터미널에서도 필요한 경우 실행한다.

```bash
export PATH="$NVM_BIN:$PATH"
node --version
pnpm --version
```

`pnpm dev`는 Finance와 개발 포털의 프론트엔드, Finance 서버를 함께 실행한다. 포털은 `http://localhost:5174`로 접속하며 포트 사용 중에는 오류로 종료한다. 포털만 실행하려면 `pnpm dev-portal`을 사용한다. Finance 화면과 서버만 함께 실행하려면 `pnpm dev-finance`를 사용한다. 서버만 실행하려면 `pnpm dev-finance-server`, Finance 프론트엔드만 실행하려면 `pnpm --filter @devflowops/finance-web dev`를 사용한다.

서버 단독 실행·빌드·상태 확인과 개발 프록시, API·DB 설정은 [Finance 서버 안내](../apps/finance-server/README.md)를 따른다. 실행 가능한 패키지와 현재 구현 범위는 [개발 진행 현황](DEVELOPMENT_STATUS.md)에서 확인한다.

현재 구현된 검사·빌드 명령은 다음과 같다.

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

Finance 브라우저 검증의 설치·실행과 격리 방식은 [Finance E2E 절차](#8-finance-브라우저-e2e)를 따른다.

문서에는 한글과 영문자만 사용한다. 숫자, 일반 문장부호, Markdown 문법과 도식용 기호는 허용하며 한자·일본어·그 밖의 언어 문자와 전각·일본어 문장부호는 금지한다. 인용도 필요한 경우 한국어로 번역한다. `pnpm lint:docs`로 Git이 추적하거나 아직 추가하지 않은 Markdown 파일(`.md`, `.mdx`, Git 제외 파일은 제외)을 검사한다. 루트 `pnpm lint`도 이 검사를 먼저 실행하며, 위반 시 파일·행·열과 문자 코드를 출력하고 실패한다.

명령의 기준은 루트와 앱별 `package.json`이다. 테스트·CI·배포 도입 여부는 [개발 진행 현황](DEVELOPMENT_STATUS.md)을 따른다. CI와 Docker에서도 동일한 Node/pnpm 버전과 frozen lockfile 설치를 사용한다.

## 4. Git / PR 습관

- Feature Branch → PR → 체크 통과 → main merge → 배포.
- 커밋 SHA를 이미지 태그 및 QA 보고서와 연결해 변경의 추적성을 확보한다.
- 개발자 로컬의 셸/OS 차이를 방지하기 위해 CI에서 반드시 install/test/build 검증한다.
- 테스트/빌드 성과 비교 시 첫 실행과 캐시 적중 실행을 섞어 비교하지 않는다.

## 5. 안전한 작업 방식

- 초기 실행에 필수적이지 않은 서비스와 유료 자원은 자동으로 생성하지 않는다.
- CI/CD 시크릿, OCI SSH 키, ChatGPT 로그인 토큰은 코드 저장소/문서/이미지에 포함하지 않는다.
- 테스트 시 실제 사용자 데이터를 사용하지 않는다.

## 6. 현재 검증 상태

실행 시점별 검사와 미확인 범위를 기록한다. 과거의 미확인 항목은 당시 범위이며 이후 결과와 구분한다. 설정 파일의 존재와 실제 확인 결과를 구분하고, 로컬 검사를 운영 배포 완료로 해석하지 않는다.

### 2026-11-10 Finance API·화면 연결 검증

| 실행한 명령                                                                     | 결과                                           |
| ------------------------------------------------------------------------------- | ---------------------------------------------- |
| `pnpm --filter @devflowops/finance-server lint`                                 | 통과                                           |
| `pnpm --filter @devflowops/finance-web lint`                                    | 통과                                           |
| `pnpm --filter @devflowops/finance-server typecheck`                            | 통과                                           |
| `pnpm --filter @devflowops/finance-web exec tsc -p tsconfig.app.json --noEmit`  | API 연결 화면과 프론트엔드 소스 타입 검사 통과 |
| `pnpm --filter @devflowops/finance-web exec tsc -p tsconfig.node.json --noEmit` | Vite 설정의 타입 검사 통과                     |
| `pnpm lint:docs`                                                                | 프로젝트 Markdown 13개 파일 언어 검사 통과     |
| `git diff --check`                                                              | 변경 내용의 공백 오류 없음                     |

- Finance 화면과 서버의 동시 실행, 서버 직접 요청과 Vite 프록시를 통한 `/api/health` 응답을 확인했다.
- 운영·기본 DB 대신 `/tmp`의 임시 SQLite 파일을 지정해 API 요청을 확인했다. 빈 목록 200, 등록 201, 수정·단건 조회 200, 삭제 204와 삭제 후 조회 404를 확인했다.
- 잘못된 금액·날짜·공백 내역, 빈 수정 요청과 잘못된 JSON 요청이 400을 반환하는 것을 확인했다.
- 같은 임시 DB로 서버를 재시작한 뒤 수정된 내역이 유지되는 것을 확인했다. 확인용 서버는 종료했다.
- `/api/openapi.json`과 `/api/docs`의 HTTP 200 응답, 생성 명세의 API 경로와 스키마를 확인했다. Swagger UI의 브라우저 렌더링은 확인하지 않았다.
- 화면 API 연결 후 별도 임시 DB로 Vite 프록시를 통한 등록 201, 목록·수정 200, 삭제 204와 삭제 후 빈 목록을 확인했다. 새 화면·폼·조회 훅·API 클라이언트 모듈도 Vite에서 HTTP 200으로 응답했다. 이는 브라우저에서 클릭·폼 입력을 실행한 검증은 아니다.
- 테스트·빌드 명령, 브라우저의 전체 사용자 흐름, Windows·ARM64 실행, 모바일 화면과 운영 배포는 확인하지 않았다. 마이그레이션 실패·롤백과 동시 요청도 아직 검증하지 않았다.

### i18next 적용 시 검증 기록

- 두 웹 앱의 lint와 프론트엔드 소스 TypeScript 검사를 통과했다.
- 브라우저의 언어 전환·새로고침·모바일 배치는 확인하지 않았으며 테스트·빌드 명령은 실행하지 않았다.
- 이 항목은 기존 기록을 모은 것이며 문서 정리 중 검사를 다시 실행한 결과가 아니다.

### 2026-11-12 문서 기준 분리 검증

- `pnpm lint:docs`: Markdown 13개 파일의 언어 검사 통과. 최초 실행은 샌드박스의 하위 git 실행 권한 오류로 중단되었고, 권한 승인 후 같은 명령을 다시 실행해 통과했다.
- 임시 Python 검사로 문서 13개의 내부 링크 93개에 대해 대상 파일과 제목 참조를 확인했다. 외부 사이트 접속과 브라우저 렌더링은 검사하지 않았다.
- `git diff --check`: 변경 내용의 공백 오류 없음.
- 문서만 변경했으며 애플리케이션 테스트·빌드 명령은 실행하지 않았다.

### 2026-11-12 Finance 브라우저 E2E 도입 검증

- Node.js `24.22.2`, pnpm `10.34.6`, Playwright `1.65.0`과 해당 Chromium을 사용했다. 패키지 설치는 pnpm으로 수행했다.
- `pnpm test:e2e`: 데스크톱 5개와 모바일 에뮬레이션 5개, 총 10개 시나리오 통과. 실제 임시 DB를 통한 CRUD·재조회·합계·필터, 입력 검증과 요청 실패 복구, 언어 선택 유지와 가로 넘침을 확인했다.
- `pnpm --filter @devflowops/finance-web lint`, `pnpm --filter @devflowops/finance-server lint`, `pnpm --filter @devflowops/finance-server typecheck` 통과.
- `pnpm --filter @devflowops/finance-web exec tsc -p tsconfig.app.json --noEmit`와 `pnpm --filter @devflowops/finance-web exec tsc -p tsconfig.node.json --noEmit` 통과. 후자는 Playwright 설정과 E2E 코드도 검사한다.
- 브라우저 설치 미완료와 Linux 라이브러리 누락으로 초기 실행이 실패했다. Chromium과 OS 의존성을 설치한 후 재실행했다. 언어 선택 메뉴를 찾지 못한 테스트는 접근성 역할·이름으로 탐색하도록 수정했다.
- HTML 보고서에 첨부한 영어 데스크톱·모바일 화면을 확인했다. 생성된 보고서와 Trace는 ESLint·Git 대상에서 제외하며 테스트 소스와 설정은 검사한다.
- 서버 종료 신호를 받으면 임시 DB를 즉시 정리하도록 보완한 뒤 전체 10개 시나리오를 다시 통과했고, 해당 실행의 임시 디렉터리가 남지 않는 것을 확인했다.
- `pnpm lint:docs`와 `git diff --check` 통과.
- 운영·기본 DB를 사용하지 않았다. 빌드 명령, Windows·ARM64, 실제 모바일 기기, Firefox·WebKit, 서버 재시작을 포함한 브라우저 흐름과 Swagger UI 브라우저 조작은 이번 범위에서 검증하지 않았다.

### 2026-11-12 전체 파이프라인 목표 문서 보완 검증

- `pnpm lint:docs`: Markdown 13개 파일의 언어 검사 통과.
- 임시 Python 검사로 문서 13개의 내부 참조 107개에 대해 대상 파일과 제목이 존재하는지 확인했다. `git diff --check`도 통과했다.
- 목표 유지 기준과 기존 파이프라인 도식·책임 설명·참조 규칙만 보완했다. 애플리케이션 테스트·빌드는 실행하지 않았으며 Mermaid 도식의 브라우저 렌더링과 파이프라인 실제 실행은 검증하지 않았다.

### 2026-11-12 Finance 1차 범위 잔여 확인

- `pnpm build`: Finance 서버·Finance 웹·포털 웹 3개 패키지 모두 성공. 이번 실행은 캐시 적중 없이 수행했다.
- `node /tmp/devflowops-verify-mvp.mjs`: 현재 환경의 임시 확인 스크립트에서 Playwright Chromium으로 빌드 결과를 검증했다. 저장소에 등록한 상시 실행 명령은 아니며 기존 `pnpm test:e2e` 10개 시나리오를 이번 작업에서 다시 실행한 것은 아니다.
- Finance 서버는 `dist/index.js`를 실행하고 Finance 웹과 포털 웹은 Vite preview로 각각 실행했다. Finance의 빌드된 화면에서 12,345원 내역을 등록하고, 같은 임시 DB로 서버 프로세스를 종료·재시작한 뒤 API와 브라우저 새로고침에서 동일 ID·금액이 유지되는 것을 확인했다.
- Finance preview의 `/api/docs`에서 Swagger UI와 OpenAPI 경로 6개가 표시되는 것을 확인했다. UI의 Try it out·Execute로 상태 확인 200, 등록 201, 목록·단건 조회 200, 수정 200, 삭제 204와 삭제 후 단건 조회 404를 확인했다. 수정 응답의 변경 금액과 삭제 후 Finance 화면의 목록도 확인했다.
- 빌드된 포털의 제목과 비활성 테스트 실행 버튼을 확인했다. Finance·Swagger UI·포털 페이지에서 처리되지 않은 JavaScript 오류는 발생하지 않았다.
- 초기 확인은 임시 스크립트가 Swagger 응답 표의 머리글과 결과 셀을 함께 선택해 중단됐다. 결과 셀만 확인하도록 스크립트를 수정한 뒤 전체 확인이 통과했으며 앱 소스 수정은 필요하지 않았다.
- 결과 JSON과 화면 캡처는 Git 제외 경로인 `apps/finance-web/test-results/mvp-verification/`에 남겼다. 확인용 서버를 모두 종료하고 이번 실행의 임시 DB 디렉터리가 남지 않는 것을 확인했다. 기본·운영 DB는 사용하지 않았다.
- 이번 확인은 현재 Linux의 로컬 빌드·preview 실행이다. Windows·ARM64, 실제 모바일 기기, Nginx·Docker·OCI 배포, 백업·복구, 마이그레이션 실패·동시 요청은 검증하지 않았다.

### 2026-11-12 포털 상단 다국어 배치 확인

- 포털 상단 제목·설명은 전체 너비의 한 행을 사용하고 상태 표시·언어 선택은 다음 행의 오른쪽에 배치하도록 CSS를 수정했다.
- 실행 중인 개발 서버에 Chromium으로 접속해 한국어·영어를 각각 1280·768·390px 너비에서 확인했다. 제목 영역 전체 너비, 제목 아래 제어 영역, 언어 선택 우측 정렬과 페이지 가로 넘침 없음을 확인했다. 영어 데스크톱·모바일 화면 캡처도 확인했다.
- `pnpm --filter @devflowops/platform-web lint`와 `git diff --check` 통과. 기존 E2E 테스트와 빌드 명령은 실행하지 않았다. 실제 모바일 기기와 다른 브라우저는 확인하지 않았다.

### 2026-11-12 포털 관리 앱 자동 발견 확인

- 실행 중인 포털에서 실제 워크스페이스 3개가 표시되고 package.json 없는 폴더는 제외되는 것을 Chromium으로 확인했다.
- 확인용 임시 폴더에 package.json을 추가·변경·삭제하며 새로고침 없이 목록이 갱신되는 것을 확인했다. 이름 변경, 빈 이름 제외와 정상 이름 복구도 확인했고 임시 폴더는 정리했다. 연속 저장 확인은 파일 감시 이벤트 처리 간격을 두고 수행했다.
- 초기에는 포털 밖의 새 폴더를 감지하지 못해 Vite 감시 범위를 apps로 보완했다. 포털 자신의 경로가 정규화되어 이름이 잘못 표시되는 문제는 워크스페이스 이름을 식별자로 사용해 수정했다.
- 1280·390px 너비의 한국어·영어 화면에서 앱 목록·유형과 가로 넘침 없음을 확인했다. 실제 모바일 기기와 다른 브라우저는 확인하지 않았다.
- `pnpm --filter @devflowops/platform-web lint`, `pnpm --filter @devflowops/platform-web exec tsc -p tsconfig.app.json --noEmit`, `pnpm --filter @devflowops/platform-web exec tsc -p tsconfig.node.json --noEmit` 모두 통과했다. 빌드와 기존 E2E 명령은 실행하지 않았다.

### 2026-11-12 포털 관리 앱 카드 배치 확인

- Chromium에서 한국어·영어 각각 1280px의 3열, 768px의 2열, 390px의 1열 배치와 카드 내부 커밋·배포 환경·배포 버전의 세로 정렬을 확인했다. 페이지 가로 넘침은 없었다.
- 브라우저 안에서만 임시 카드 4개를 복제해 총 7개 카드가 3열 3행으로 배치되는 것을 확인하고 복제한 카드는 제거했다. 저장소의 앱 목록이나 패키지는 추가하지 않았다.
- 이후 사용자 요청에 따라 카드 내부를 앱 이름 영역과 정보 영역의 좌우 배치로 수정했다. 같은 화면 너비·언어 조합에서 두 영역이 나란히 놓이고 오른쪽 정보 항목만 세로로 정렬되며 가로 넘침이 없는 것을 다시 확인했다.
- 오른쪽 정보 텍스트를 우측 정렬하고 글자 크기를 2px 줄였다. 한국어·영어의 1280·768·390px 화면에서 라벨 12.4px·값 14px, 우측 정렬과 기존 좌우 배치 유지, 가로 넘침 없음을 확인했다.
- `pnpm --filter @devflowops/platform-web lint`와 `git diff --check` 통과. 빌드·기존 E2E 명령, 실제 모바일 기기와 다른 브라우저는 이번 범위에서 확인하지 않았다.

### 2026-11-12 의미 기반 번역 키 전환 확인

- Finance의 기본 키 126개와 포털의 기본 키 44개를 의미 기반 영문 키로 전환했다. 영어의 복수형 키 4개도 함께 전환했다.
- 임시 대조 스크립트에서 기존 한국어·영어 문구, 보간 값과 복수형을 보존한 것을 확인했다. TypeScript 구문 분석으로 정적 번역 호출 165개의 참조와 동적 메시지·앱 유형에 사용하는 키가 두 언어에 존재하는지 확인했다.
- 두 웹 앱의 lint와 `tsconfig.app.json`의 TypeScript 검사가 통과했다.
- Chromium에서 Finance 조회·입력·저장 오류와 성공 안내의 언어 전환, 단수·복수형, 이름 보간, 사용자 입력과 기본 카테고리 보존을 확인했다. Finance는 가상 API 응답을 사용해 DB를 변경하지 않았다.
- 포털 앱 유형·선택한 앱 제목·미수집 상태·실행 이력·문서 제목과 언어 선택 저장을 한국어·영어로 확인했다. Finance 화면은 1280·390px에서 의미 기반 키가 그대로 노출되지 않는 것도 확인했다.
- 빌드와 기존 E2E 명령, 실제 모바일 기기와 다른 브라우저는 이번 작업에서 확인하지 않았다.

### 2026-11-12 번역 JSON 최대 3단계 분류 확인

- 두 앱의 한국어·영어 JSON을 기능별 중첩 객체로 변환하고 문자열 값까지의 최대 깊이가 3단계인지 확인했다. 기존 문구·보간·복수형과 번역 항목 수는 유지했다.
- 실제 i18next 인스턴스에서 중첩 경로 조회와 영어 단수·복수형, 앱 이름 보간을 확인했다. TypeScript 구문 분석으로 정적 번역 호출 165개의 참조와 이전 앱 접두사 키가 남지 않은 것을 확인했다.
- 두 웹 앱의 lint와 `tsconfig.app.json`의 TypeScript 검사가 통과했다.
- Chromium에서 한국어·영어 전환, Finance 오류·성공 안내·복수형·사용자 입력과 기본 카테고리 보존, 포털 앱 유형·선택·문서 제목·언어 선택 저장을 확인했다. Finance는 가상 API 응답을 사용해 DB를 변경하지 않았다.
- 빌드와 기존 E2E 명령, 실제 모바일 기기와 다른 브라우저는 이번 작업에서 확인하지 않았다.

### 2026-11-13 진행 현황 문서 갱신

- 진행 현황을 현재 소스·설정과 대조해 Finance의 E2E 실행 구성, 미연결 자동화 범위와 포털의 결과 미수집·실행 요청 비활성 상태를 정리했다. 앱 구현은 변경하지 않았다.
- `pnpm lint:docs`: 최초 실행은 샌드박스의 하위 git 실행 제한으로 중단됐으며, 권한 승인 후 재실행해 Markdown 13개 파일의 언어 검사를 통과했다.
- 애플리케이션 테스트·빌드는 실행하지 않았다. 기존 검증 기록을 이번 실행 결과로 갱신하지 않았으며 배포 환경도 확인하지 않았다.

### 2026-11-13 React 학습 가이드 현행화

- Finance의 App·거래 Hook·패널·폼·API 클라이언트, 두 앱의 다국어 초기화, 포털 앱 선택·자동 발견과 Playwright 시나리오를 읽고 학습 설명을 대조했다. 초기 샘플 기준 설명과 API·테스트 도입 전제로 남아 있던 연습 순서를 수정했다.
- `pnpm lint:docs`와 `git diff --check` 통과. 문서의 상대 파일 링크 대상도 확인했다.
- 앱 코드와 구현 상태는 변경하지 않았다. 애플리케이션 테스트·빌드와 브라우저 확인은 실행하지 않았으며 학습 예제를 별도로 실행하지 않았다.

### 2026-11-14 개발 도구와 의존성 준비 확인

- `nvm install 24.22.2`와 `npm install --global pnpm@10.34.6`으로 고정 버전을 설치했다. 기존 pnpm 경로가 먼저 선택되어 현재 Node의 전역 도구 경로를 우선한 뒤 버전을 확인했다.
- `pnpm install --frozen-lockfile`: 워크스페이스 의존성 설치 성공. lockfile 변경 없이 설치했다.
- `pnpm lint`: 문서 언어 검사와 세 패키지 lint 통과. 최초 실행은 샌드박스의 하위 git 실행 제한으로 중단됐으며 권한 승인 후 같은 명령을 재실행해 통과했다.
- `pnpm typecheck`, `pnpm build`: 세 패키지 모두 통과. 두 명령 모두 Turbo 캐시 적중 없이 실행했다.
- 이번 작업은 개발 도구 설치와 기본 검사이며, E2E·브라우저 실행·Windows·ARM64·컨테이너·운영 배포는 검증하지 않았다. 애플리케이션 기능과 기본·운영 DB는 변경하지 않았다.

### 2026-11-14 Finance 단위·API 테스트 도입 검증

- Node.js `24.22.2`, pnpm `10.34.6`, Vitest `5.1.0`을 사용했다. 두 Finance 패키지에 개발 의존성을 추가하고 lockfile을 갱신했다.
- `pnpm test`: API 32개, DB 4개, 월별 집계 6개로 총 42개 통과. 첫 실행은 두 패키지 모두 캐시 적중 없이 수행했다. 테스트의 JSON 응답 타입 처리를 수정한 후 재실행에서는 서버 36개를 다시 실행했고 웹 6개는 Turbo 캐시를 사용했다.
- 메모리 DB로 CRUD·날짜와 ID 정렬·입력 검증·공통 오류·OpenAPI 제공을 검사했다. 임시 파일 DB의 재연결 후 저장 유지, DB 버전 거부·SQL 실패 시 트랜잭션 종료·SQL 제약조건과 월별 집계의 연말·월말·윤일·큰 금액·내역 변경 후 재집계를 확인했다. 테스트 종료 후 해당 접두사의 임시 DB 디렉터리가 남지 않는 것을 확인했다.
- `pnpm lint`: 문서 언어 검사와 세 패키지 lint 통과. 문서 검사의 하위 git 실행 제한 때문에 권한을 승인받아 실행했다.
- `pnpm typecheck`: 테스트의 JSON 응답을 unknown으로 처리하는 초기 타입 오류를 수정한 후 세 패키지 통과. 최종 실행은 웹 두 패키지의 캐시를 사용하고 서버의 소스·테스트·설정을 다시 검사했다.
- `pnpm build`: 세 패키지 모두 캐시 적중 없이 통과. 서버 테스트는 배포용 dist에 포함하지 않는다.
- `pnpm test:e2e`: 제한 환경에서는 전용 서버 시작이 실패했다. 권한 승인 후 실행에서는 Chromium 실행 파일 누락으로 10개 모두 브라우저 시작 전 실패했다. `pnpm --filter @devflowops/finance-web exec playwright install chromium`으로 설치한 뒤 재실행했으나 `libnspr4.so` 등 OS 라이브러리 누락으로 10개 모두 브라우저 시작 전 실패했다.
- `pnpm --filter @devflowops/finance-web exec playwright install-deps chromium`: sudo 인증용 터미널이 필요해 실패했다. OS 의존성 설치와 E2E 통과는 이번 작업에서 확인하지 못했다. 앱 화면 회귀는 브라우저에서 재검증하지 못했으며 Windows·ARM64·실제 모바일 기기·컨테이너·CI·운영 배포도 검증하지 않았다. 기본·운영 DB는 사용하지 않았다.

### 2026-11-14 E2E 재개 안내 문서 확인

- 로컬 E2E 미완료가 후속 개발을 막지 않는다는 기준과 다른 환경에서의 설치·실행·결과 기록 절차를 추가했다.
- `pnpm lint:docs`와 `git diff --check` 통과. 문서만 변경했으며 앱 테스트·빌드·OS 의존성 설치와 E2E는 재실행하지 않았다.

### 2026-11-14 로컬 pnpm 실행 경로 확인

- 초기 `node --version`은 `v26.13.0`이었으며 `pnpm --version`은 자동 전환 대상 실행 파일 누락으로 실패했다. 선택된 pnpm은 `PNPM_HOME` 아래에서 Node 26의 전역 설치를 가리켰다.
- `nvm use` 후 `export PATH="$NVM_BIN:$PATH"`를 적용하자 `node --version`은 `v24.22.2`, `pnpm --version`은 `10.34.6`으로 정상 출력됐다. 사용자 터미널과 새 터미널의 경로는 별도로 적용해야 한다.
- `pnpm lint:docs`는 제한 환경의 하위 Git 실행 오류 후 권한을 승인받아 재실행하여 통과했다. 앱 실행·테스트·빌드와 영구 셸 설정 변경은 수행하지 않았다.

### 2026-11-14 E2E 실패 원인 재확인

- 고정 Node.js `24.22.2`와 pnpm `10.34.6` 경로를 적용해 `pnpm test:e2e`를 실행했다. 제한 환경에서는 전용 서버 시작이 실패했고, 권한 승인 후 같은 명령을 재실행했다.
- 전용 API·Vite 서버는 시작됐으나 데스크톱·모바일 총 10개 모두 Chromium 시작 단계에서 `libnspr4.so` 누락으로 실패했다. 화면 동작과 현재 코드의 브라우저 회귀 여부는 검증하지 못했다.
- 앱 코드와 E2E 설정은 변경하지 않았고 OS 의존성 설치도 수행하지 않았다. 시스템 의존성을 준비한 뒤 전체 E2E를 재실행해야 한다.

### 2026-11-14 OS 의존성 설치 후 E2E 재검증

- 사용자 측 OS 의존성 설치 후 고정 Node.js `24.22.2`와 pnpm `10.34.6`으로 `pnpm test:e2e`를 재실행했다. 제한 환경에서는 전용 서버 시작이 실패했으며, 권한 승인 후 실행은 통과했다.
- Chromium 데스크톱 5개와 모바일 에뮬레이션 5개로 총 10개가 통과했다. Playwright 보고 실행 시간은 `28.2s`다. 이전의 공유 라이브러리 누락으로 인한 브라우저 시작 실패는 이번 실행에서 재현되지 않았다.
- 등록·재조회·수정·삭제와 월별 합계, 종류 필터, 잘못된 입력과 저장 실패 후 재시도, 조회 실패 복구, 언어 선택 유지와 화면 넘침을 검사했다. 실행별 임시 DB를 사용하며 기본·운영 DB는 사용하지 않았다.
- 앱 코드와 E2E 설정은 변경하지 않았다. 실제 모바일 기기·다른 브라우저·Windows·ARM64·컨테이너·CI·운영 배포는 이번 실행에서 검증하지 않았다. 단위·API 테스트와 앱 lint·타입 검사·빌드도 재실행하지 않았다.
- `pnpm lint:docs`는 제한 환경의 하위 Git 실행 오류 후 권한을 승인받아 통과했다. `git diff --check`도 통과했다.

### 2026-11-14 충돌 해결 및 push 상태 점검

- `git status`, `git reflog --all`, 커밋 간 diff와 `git ls-remote origin refs/heads/main`으로 확인했다. rebase는 미완료이며 HEAD는 `a33bebb`, 로컬과 원격 main은 `55772be`다. 기존 원격 `ccbe6ae`의 문서 변경은 현재 원격 main 이력에서 빠졌고 로컬 rebase 이력에는 남아 있다.
- 개발 가이드에 충돌 표시 3개가 커밋된 상태이며 `git diff --check HEAD~2 HEAD`가 이를 검출했다. 진행 현황에도 Vitest가 구현과 미구현 양쪽에 기록되어 있다. 점검 중 충돌 해결, rebase 완료와 push는 수행하지 않았다.
- Node.js `24.22.2`와 pnpm `10.34.6`으로 `pnpm exec turbo run test typecheck build --force`를 실행해 캐시 없이 8개 작업이 통과했다. Finance 서버 36개와 웹 6개 테스트가 통과했다. `pnpm lint`는 문서 언어 검사 통과와 앱 lint 캐시 재사용으로 완료됐다.
- 최초 테스트 명령은 잘못 전달한 `--force` 옵션으로 실패해 위 명령으로 바로잡았다. 최초 lint의 하위 Git 실행 제한과 원격 조회의 SSH 설정 오류는 권한 승인 후 재실행으로 해소했다. E2E, CI와 운영 배포는 이번에 검증하지 않았다. 현재 HEAD와 원격 main의 앱 코드와 lockfile은 동일하다.

### 2026-11-14 현재 구현 기준 충돌 정리

- 과거 파일로 되돌리지 않고 현재 작업 파일의 충돌 표시를 제거했다. 기존 검증 이력은 보존하고 Finance 단계와 미구현 목록을 실제 Vitest 구성에 맞췄다. 앱 코드와 의존성은 변경하지 않았다.
- `pnpm lint:docs`와 `git diff --check`가 통과했고 추적 파일에 충돌 표시가 없는 것을 확인했다. 직전 점검에서 통과한 단위·API 테스트, 타입 검사와 빌드는 이번 문서 수정 후 재실행하지 않는다. E2E, CI와 운영 배포는 미검증이다.

### 2026-11-14 PR CI와 자동 병합 구성 검증

- `ci/pr-checks-auto-merge` 작업 브랜치에서 CI와 자동 병합 워크플로를 작성했다. main 직접 push 대신 PR로 반영하는 운영 기준을 결정 기록에 추가했다.
- Node.js `24.22.2`와 pnpm `10.34.6`에서 `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build`가 통과했다. 앱 작업은 Turbo 캐시를 재사용했으며 단위/API 테스트는 기존 서버 36개·웹 6개의 통과 결과를 재사용했다. 문서 언어 검사는 직접 실행했다.
- `pnpm test:e2e`는 Chromium 데스크톱 5개·모바일 에뮬레이션 5개로 총 10개가 통과했다. Playwright 보고 시간은 `28.0s`이며 실행별 임시 DB를 사용했다. 기본·운영 DB는 사용하지 않았다.
- `actionlint 1.7.7`로 두 워크플로의 문법·표현식을 검사해 통과했다. 실행 파일은 OS 임시 경로에 내려받았고 프로젝트 의존성은 추가하지 않았다. `git diff --check`도 통과했다.
- GitHub 호스팅 runner의 실제 CI, main 보호 규칙과 자동 병합 설정 적용, CI 실패 시 병합 차단, Draft 전환과 최신 커밋 비교의 실제 GitHub 동작은 미검증이다. 로컬에는 GitHub CLI와 연결된 GitHub 플러그인이 없어 저장소 설정을 적용하지 않았다. Windows·ARM64·컨테이너·배포도 이번에 검증하지 않았다.

### 2026-11-14 Compose 배포 골격 확인

- `deploy/compose.yaml`과 안내 문서를 추가했다. Python PyYAML로 YAML 파싱과 3개 서비스, DB 절대 경로와 API 호스트 포트 비공개 구성을 확인했다.
- `pnpm lint:docs`가 Markdown 14개 파일을 검사해 통과했고 `git diff --check`도 통과했다.
- 현재 환경에 Docker 실행 파일이 없어 `docker compose config`, 이미지 빌드와 컨테이너 기동은 검증하지 못했다. 서버 수신 주소와 웹 프록시 연결도 후속 작업이며 이번 변경은 실제 배포 완료를 뜻하지 않는다.
- 앱 코드는 변경하지 않아 앱 테스트·빌드·E2E는 재실행하지 않았다. OCI의 실행 환경과 볼륨 권한·ARM64 호환성은 이번 작업에서 검증하지 않았다.

### 2026-11-14 GitHub PR 병합과 CI 결과 확인

- 이전 점검에서 공개 GitHub API로 [PR 1](https://github.com/Vva1111/dev-flow-ops/pull/1)의 병합 완료와 커밋 `b437c1c`를 확인했다. [PR CI](https://github.com/Vva1111/dev-flow-ops/actions/runs/43578414736)와 [main push CI](https://github.com/Vva1111/dev-flow-ops/actions/runs/43578598782) 모두 quality·Finance E2E 작업이 success였다. 이번 문서 작업에서 원격 실행을 다시 수행한 결과는 아니다.
- main push CI에 대한 [Auto merge 실행](https://github.com/Vva1111/dev-flow-ops/actions/runs/43578704035)은 skipped였다. PR 이벤트만 병합하도록 작성된 조건에 따른 결과이며 후속 PR의 자동 병합 성공을 입증하지 않는다.
- 당시 `git fetch --prune origin`과 `git ls-remote`로 원격 작업 브랜치 삭제와 main 커밋을 확인했다. 로컬도 main을 fast-forward하고 병합된 작업 브랜치를 삭제해 동기화했다. 현재 Compose 작업은 별도 `deploy/compose` 브랜치에서 진행한다.
- main 보호 규칙·자동 병합 허용 설정, 실패 시 병합 차단과 실제 자동 병합은 직접 확인하지 못했다.

### 2026-11-14 진행 기록과 배포 준비 문서 갱신

- PR CI의 실제 통과와 자동 병합 미검증을 구분하고 Compose 골격·named volume 유지 결정·OCI 사용자 확인 범위·SSH 정보 등록 위치와 후속 작업 순서를 각 기준 문서에 반영했다.
- `pnpm lint:docs`는 Markdown 14개 파일을 검사해 통과했고 `git diff --check`도 통과했다. 앱 코드·Compose·CI 실행 설정은 이번 문서 갱신에서 변경하지 않았다.
- 앱 검사·E2E·GitHub CI·OCI 접속은 재실행하지 않았다. 기존 확인 기록은 이전 점검 결과로 남겼으며 새로운 검증 결과로 취급하지 않는다.

### 2026-11-17 OCI SSH 접속 확인 워크플로 추가

- `pnpm lint:docs`는 최초 실행에서 샌드박스의 Git 하위 프로세스 실행 제한으로 실패했으며, 권한 확장 후 다시 실행해 Markdown 14개 파일 검사를 통과했다. `git diff --check`도 통과했다.
- GitHub Actions 실행과 실제 OCI SSH 접속은 아직 검증하지 않았다. 앱 코드 변경이 없어 앱 테스트·빌드·E2E는 실행하지 않았다.

### 2026-11-17 이미지 빌드와 GHCR 발행 구성

- `pnpm lint:docs`는 Markdown 14개 파일 검사를 통과했고 `git diff --check`도 통과했다. Git 하위 프로세스 제한을 피하기 위해 문서 검사는 앞서 승인된 권한 확장으로 실행했다.
- `python3`의 PyYAML로 CI·SSH 워크플로와 Compose의 YAML 3개 파일을 읽었으며, 워크플로의 run 블록 13개를 `bash -n`으로 확인해 구문 검사를 통과했다. GitHub Actions의 전체 스키마·표현식이나 Dockerfile의 실제 빌드를 검증한 결과는 아니다.
- 현재 환경에서 `command -v docker`와 `command -v actionlint`는 설치 경로를 찾지 못했다. 실제 이미지 빌드·GHCR push·Nginx 실행·컨테이너 간 통신·볼륨 권한·amd64와 arm64 실행은 검증하지 않았다. 앱 테스트·빌드·E2E는 사용자 작업 규칙에 따라 실행하지 않았다.

### 2026-11-17 이미지 태그의 한국 시간 적용

- `pnpm lint:docs`는 Markdown 14개 파일 검사를 통과했고 `git diff --check`도 통과했다. 문서 검사는 앞서 승인된 권한 확장으로 실행했다.
- `python3`의 PyYAML로 CI YAML을 읽고 run 블록 13개를 `bash -n`으로 확인해 구문 검사를 통과했다. 실제 Actions의 공통 output 전달과 GHCR 태그 발행은 검증하지 않았다. 앱 테스트·빌드는 실행하지 않았다.

### 2026-11-19 CI의 OCI 접속 및 제어 확인 연결

- 사용자가 기존 수동 SSH 확인의 `ubuntu`, `Linux 5.15.0-1045-oracle x86_64`, `OCI SSH OK` 로그를 제공했다. 이는 사용자 보고이며 에이전트의 직접 접속 검증 결과가 아니다.
- `python3`의 PyYAML로 변경한 워크플로 YAML 2개를 읽고 run 블록 15개를 `bash -n`으로 검사해 구문 검사를 통과했다. `git diff --check`도 통과했다. GitHub Actions의 전체 스키마·표현식을 검증한 결과는 아니다.
- `pnpm lint:docs`는 최초 샌드박스의 Git 하위 프로세스 실행 제한으로 실패했고 권한 확장 후 Markdown 14개 파일 검사를 통과했다.
- 새 CI 연결의 GitHub 실행·원격 임시 파일 제어·실패 전달은 검증하지 않았다. 앱 테스트·빌드·E2E는 사용자 작업 규칙에 따라 실행하지 않았다.

### 2026-12-01 main CI와 GHCR 이미지 확인

- `curl`로 공개 GitHub Actions API의 main 실행 목록과 작업 결과를 조회했다. 최신 [PR CI 실행](https://github.com/Vva1111/dev-flow-ops/actions/runs/45771618368)은 2026-11-26 한국 시간 15:55에 시작했으며 커밋은 `b180957e0012db8afdde671f6f240ecbd467f84c`다. 품질 검사, Finance E2E, 앱 3개의 이미지 발행, OCI SSH 접속과 원격 임시 파일 제어 작업이 모두 success였다. 기존 실행 결과 조회이며 이번에 CI나 SSH를 재실행하지 않았다.
- Python 표준 라이브러리로 GHCR의 익명 읽기 토큰을 받아 태그 목록과 OCI image index를 조회했다. `ghcr.io/vva1111/dev-flow-ops/` 아래 `finance-web`, `finance-server`, `platform-web` 모두 공통 태그 `20261126-155620-b180957`이 존재하며 각각 `linux/amd64`, `linux/arm64` manifest를 포함했다.
- `finance-web` image index digest는 `sha256:574209ad666653eb7c8a251f65a158f8fa8d8330aba6446e5b7e0934dc525ab3`다.
- `finance-server` image index digest는 `sha256:ac734a64f52953625a30a5ffca29adf8f16b6459cf7c2fe536e947c51b0dab14`다.
- `platform-web` image index digest는 `sha256:98f65dd7cd8a37e6ad2afe550592510285658890354eecd80cc5e5255985a454`다.
- OCI의 현재 Docker·Compose 설치, 이미지 pull, 컨테이너 기동, 볼륨 권한, 실제 아키텍처별 실행과 배포 후 QA는 확인하지 않았다. 앱 테스트·빌드는 재실행하지 않았으며 앱 구현과 배포 설정은 변경하지 않았다.
- `pnpm lint:docs`는 샌드박스의 Git 하위 프로세스 제한으로 최초 실패한 뒤 권한 확장으로 Markdown 14개 파일 검사를 통과했다. `git diff --check`도 통과했다.

### 2026-12-01 Finance DB 외부 볼륨 설정

- Compose의 Finance DB 볼륨을 사전 생성한 외부 named volume으로 변경하고 배포 안내·결정 기록·아키텍처·개발 진행 현황에 반영했다. 기존 볼륨의 데이터는 자동 이전되지 않으므로 준비 절차에 기존 연결 확인을 포함했다.
- `pnpm lint:docs`는 권한 확장으로 Markdown 14개 파일 검사를 통과했고 `git diff --check`도 통과했다.
- `command -v docker`에서 실행 파일을 찾지 못해 `docker compose config`는 실행하지 못했다. OCI 볼륨 생성·쓰기 권한·데이터 이전·컨테이너 기동은 검증하지 않았다. 앱 테스트·빌드는 실행하지 않았다.

### 2026-12-01 Compose 이미지 직접 지정

- 사용자의 요청으로 `deploy/compose.yaml`의 서비스 3개에 앞서 GHCR에서 확인한 이미지 주소와 공통 태그 `20261126-155620-b180957`을 직접 지정했다. 배포 안내의 이미지 환경변수 절차도 갱신했다.
- `pnpm lint:docs`와 `git diff --check`로 문서 언어와 공백 오류를 검사한다. 이번 변경에서 앱 테스트·빌드는 실행하지 않는다. 로컬에 Docker가 없어 Compose 실행과 OCI 컨테이너 기동은 검증하지 못했다.

### 2026-12-01 Compose 공통 이미지 태그 분리

- Compose의 이미지 이름을 유지하고 공통 태그를 필수 `IMAGE_TAG` 환경변수로 분리했다. `deploy/.env.example`과 서버·저장소 실행 절차를 추가하고 결정 기록·개발 진행 현황을 갱신했다. 자동 배포와 서버 파일 변경은 수행하지 않았다.
- `pnpm lint:docs`는 권한 확장으로 Markdown 14개 파일 검사를 통과했고 `git diff --check`도 통과했다.
- 앱 테스트·빌드는 실행하지 않았다. 로컬에 Docker가 없어 Compose의 실제 보간·기동과 OCI 배포는 검증하지 못했다.

### 2026-12-01 CI 이미지 태그의 OCI 전달 구성

- CI가 생성한 공통 태그를 이미지 3개 발행 성공 후 재사용 SSH 워크플로에 전달하고 서버의 배포 환경 파일을 갱신하도록 구성했다. 수동 접속 확인은 환경 파일을 변경하지 않으며 이미지 pull·컨테이너 교체는 포함하지 않았다.
- Python PyYAML로 워크플로 YAML 2개를 읽고 `bash -n`으로 run 블록 15개의 구문 검사를 통과했다. `git diff --check`도 통과했다. 전체 Actions 스키마와 표현식 동작을 검증한 결과는 아니다.
- `pnpm lint:docs`는 권한 확장으로 Markdown 14개 파일 검사를 통과했다.
- 실제 GitHub CI·OCI 환경 파일 갱신·SSH 실패 전달은 실행하지 않았다. 앱 테스트·빌드도 실행하지 않았다.

### 2026-12-01 OCI 이미지 pull과 컨테이너 교체 구성

- 공통 태그 전달에 Compose 구성 확인·이미지 pull·컨테이너 교체·실행 상태 대기를 연결했다. 원격 배포 경로를 안내에 맞춰 `~/frontend-project/devflowops`로 통일하고 파일 잠금을 추가했다. Compose 네트워크의 잘못된 문자열 선언은 앱별 name 매핑으로 수정했다.
- Python PyYAML로 워크플로·Compose YAML 3개를 읽고 `bash -n`으로 run 블록 15개의 구문 검사를 통과했다. `git diff --check`도 통과했다. Actions 전체 스키마와 실제 Compose 동작을 검증한 결과는 아니다.
- `pnpm lint:docs`는 권한 확장으로 Markdown 14개 파일 검사를 통과했다.
- `command -v docker`에서 실행 파일을 찾지 못해 Compose 보간·pull·기동은 실행하지 못했다. 실제 GitHub CI·OCI 배포·실패 복구·HTTP와 DB 준비 상태는 미검증이다. 앱 테스트·빌드는 실행하지 않았다.

### 2026-12-01 서버의 기존 외부 네트워크 참조로 수정

- 사용자가 서버에 기존 네트워크를 준비했다고 정정했다. 임의로 분리했던 네트워크 이름을 수정해 Compose의 두 네트워크 키가 모두 외부 `dev-flow-ops`를 참조하도록 했다. 서버 네트워크를 변경하거나 생성하지 않았다.
- `pnpm lint:docs`는 권한 확장으로 Markdown 14개 파일 검사를 통과했고 `git diff --check`도 통과했다.
- 실제 Compose·서버 연결은 실행하지 않았고 앱 테스트·빌드도 실행하지 않았다.

## 7. 화면 다국어 작업

- Finance와 포털은 각각 `src/i18n/index.ts`에서 i18next를 초기화하고 `src/main.tsx`에서 화면 렌더링 전에 불러온다. 번역 JSON은 앱별 `src/i18n/locales/ko.json`, `en.json`에서 관리하며 네트워크 요청 없이 번들에 포함한다.
- 기본 언어와 누락 번역의 대체 언어는 한국어다. 지원 언어는 `ko`, `en`이며 상단 선택에서 전환한다. localStorage의 `devflowops.language`에 선택을 저장하고, 잘못된 저장값이나 저장소 접근 제한 시 한국어로 시작한다. 저장은 origin별이므로 개발 포트가 다른 두 앱의 선택은 서로 독립적이다.
- 번역 키는 `common.language`, `transactions.errors.connection`, `apps.selectLabel`처럼 영역·기능·의미를 나타내는 영문 식별자로 작성한다. 앱별 파일이 분리되어 있으므로 `finance`·`portal` 접두사는 붙이지 않는다. 화면 문구가 바뀌어도 의미가 같으면 키는 유지하며 한국어 문장 자체를 키로 사용하지 않는다.
- JSON은 기능별 중첩 객체로 분류하고 문자열 값까지의 깊이를 최대 3단계로 제한한다. 예를 들어 `transactions` 아래 `errors` 아래 `connection`을 둔다. 공통 문구는 `common`, 앱별 문구는 `transactions`·`pipeline` 등의 기능 아래 관리한다.
- `keySeparator: '.'`로 중첩 경로를 조회하고 `nsSeparator: false`는 유지한다. JSON 속성명에 점을 넣거나 중첩 경로와 평면 키를 섞지 않는다. 새 키는 두 언어에 같은 구조로 추가하고 컴포넌트에서 `useTranslation`의 `t`로 표시한다.
- 동적 값은 `{{name}}`, `{{amount}}`처럼 보간한다. 개수에 따른 영어 문구는 `_one`, `_other`로 구분한다. HTML 문자열을 삽입하지 않고 React의 텍스트 렌더링을 사용한다.
- 언어 전환 시 문서의 `lang`을 갱신한다. 포털 제목도 번역하며 Finance 제목은 고정 브랜드명을 유지한다. 날짜·금액은 Finance의 `src/i18n/format.ts`에서 Intl로 표시하고, 금액 통화는 KRW를 유지한다. 날짜 입력과 API의 `YYYY-MM-DD` 계약은 유지한다.
- API 클라이언트는 오류 코드를 의미 기반 안내 키로 매핑한다. 폼 오류와 성공 안내도 키를 저장하고 표시 시점에 번역하여 언어 전환을 반영한다. 사용자 입력과 저장된 거래 내역·카테고리는 번역하거나 변경하지 않는다. 기본 카테고리인 `미분류`의 저장 값도 유지하며 화면 입력 예시의 번역과 구분한다. 브라우저 기본 입력 검증 문구는 브라우저 설정을 따른다.

## 8. Finance 브라우저 E2E

저장소의 고정 Node.js와 pnpm으로 의존성을 설치한 뒤, 처음 실행하는 환경에서는 Chromium을 준비한다.

```bash
pnpm --filter @devflowops/finance-web exec playwright install chromium
pnpm test:e2e
```

- Playwright 설정과 시나리오는 `apps/finance-web/playwright.config.ts`와 `e2e/`에서 관리한다. Chromium의 데스크톱·모바일 에뮬레이션으로 실행하며 실제 모바일 기기 검증과는 구분한다.
- 실행기는 API를 `127.0.0.1:3101`, Vite를 `127.0.0.1:5180`에서 시작한다. 포트가 사용 중이면 실패하며 기존 개발 서버를 재사용하지 않는다.
- `apps/finance-server/scripts/serve-e2e.mjs`가 OS 임시 디렉터리 안에 실행별 DB를 만든다. 기존 `FINANCE_DB_PATH`와 기본 Finance DB는 사용하지 않으며 서버 정상 종료 시 임시 디렉터리를 정리한다.
- 테스트는 한 worker에서 순서대로 실행하고 각 사례를 시작하기 전 임시 DB의 거래를 삭제한다. 브라우저의 저장소와 언어 선택은 사례별 새 컨텍스트로 분리한다.
- Vite의 `e2e` 모드는 전용 API로 프록시한다. 일반 개발 실행은 기존 API 주소를 사용한다.
- 등록·재조회·수정·삭제, 삭제 취소와 실패 후 재시도, 월별 합계와 종류 필터, 잘못된 입력, 조회·저장 실패 복구, 언어 선택 저장과 화면 너비 넘침을 검증한다. 네트워크 실패는 브라우저 요청을 가로채 재현하고 정상 CRUD는 실제 임시 DB와 연결한다.
- HTML 보고서는 `apps/finance-web/playwright-report/`, 실패한 실행의 스크린샷·Trace는 `apps/finance-web/test-results/`에 생성되며 Git에서 제외한다. `pnpm --filter @devflowops/finance-web exec playwright show-report`로 보고서를 연다.
- 강제 종료로 남은 `devflowops-finance-e2e-` 임시 디렉터리는 실행 중인 E2E 서버가 없는지 확인한 뒤 정리한다. 브라우저 구동에 필요한 OS 라이브러리 설치는 환경별로 확인한다.

Linux에서 공유 라이브러리 누락으로 브라우저를 시작하지 못하면 다음 명령으로 OS 의존성을 설치한다. 관리자 권한과 네트워크 연결이 필요할 수 있다.

```bash
pnpm --filter @devflowops/finance-web exec playwright install-deps chromium
```

### 환경을 옮겨 E2E를 재개할 때

- 2026-11-14의 Ubuntu 환경에서는 Chromium 설치 후에도 `libnspr4.so`, `libnss3.so`, `libnssutil3.so`, `libasound.so.2`가 누락되어 브라우저를 시작하지 못했다. 이는 npm 의존성이 아닌 Linux 시스템 라이브러리이며, 다른 환경의 누락 항목은 다를 수 있다.
- 당시 OS 의존성 설치는 sudo 인증용 터미널이 필요해 중단됐다. 설치 권한이 있는 일반 터미널이나 CI 실행 환경에서 아래 절차로 재개한다. Windows에서는 Linux용 OS 의존성 설치 단계를 적용하지 않는다.
- 고정 Node.js·pnpm 준비는 [새 환경 설치 절차](#3-새-환경-설치-및-현재-명령)를 따른다. 저장소 루트에서 lockfile 기준으로 설치하고, 해당 Playwright 버전의 Chromium을 준비한 뒤 E2E를 실행한다.

```bash
pnpm install --frozen-lockfile
pnpm --filter @devflowops/finance-web exec playwright install chromium
```

Linux에서는 필요한 OS 의존성도 설치한다. sudo 인증이 필요하면 입력 가능한 터미널에서 실행한다.

```bash
pnpm --filter @devflowops/finance-web exec playwright install-deps chromium
pnpm test:e2e
```

Windows에서는 Chromium 설치 후 바로 `pnpm test:e2e`를 실행한다. 결과는 실행일·환경·명령·성공 또는 실패 원인과 함께 [검증 기록](#6-현재-검증-상태)에 남긴다. 이전 환경의 통과 기록으로 현재 환경의 검증을 대신하지 않는다.

로컬 E2E 미완료 상태에서도 단위·API 테스트와 PR CI 구성 등 후속 개발은 진행할 수 있다. PR CI에 Chromium·OS 의존성 설치와 E2E 실행을 연결하는 작업도 진행할 수 있으며, CI에서의 실제 통과 여부는 별도로 확인한다. 브라우저 시작 전 실패는 E2E 성공으로 처리하지 않으며, 필수 검사가 실패하거나 미실행인 상태에서 배포 검증 완료로 판단하지 않는다.

## 9. 포털 관리 앱 자동 발견

- `apps/<앱 폴더>/package.json`에 비어 있지 않은 이름이 있으면 포털이 목록에 자동으로 표시한다. 현재 `pnpm-workspace.yaml`의 `apps/*` 범위에 맞춘 탐색이며, 폴더만 있거나 이름이 없는 항목은 제외한다. 새 패키지는 기존 개발 규칙에 따라 설치·실행 구성을 갖춘다.
- 표시는 `src/app/applications.ts`에서 Vite의 import.meta.glob으로 구성한다. 앱 ID와 워크스페이스 표시는 package.json의 이름을 사용하고 카드 제목은 이름의 마지막 부분을 사용한다. 이름이 `-web`으로 끝나면 웹 앱, `-server`면 서버, 나머지는 앱으로 표시한다.
- 개발 서버는 apps 디렉터리도 감시해 package.json 추가·변경·삭제를 화면에 반영한다. 앱 이름은 번역하지 않으며 유형과 안내 문구만 한국어·영어로 전환한다.
- 빌드된 포털의 목록은 빌드 당시의 저장소 내용을 반영한다. 앱 변경을 배포 화면에 적용하려면 포털을 다시 빌드·배포한다. 루트 Turbo의 globalDependencies에 `apps/*/package.json`을 포함해 패키지 정보 변경 시 이전 빌드 캐시를 재사용하지 않도록 한다.
- 목록 발견은 실제 실행·배포 등록과 분리한다. 발견한 앱의 스크립트를 자동 실행하지 않고 CI·배포 결과나 권한이 연결된 것으로 표시하지 않는다. 실행 대상 등록은 별도 계약과 접근 제어를 마련한 뒤 도입한다.

## 10. Finance 단위·API 테스트

고정 Node.js와 pnpm으로 의존성을 설치한 뒤 저장소 루트에서 실행한다.

```bash
pnpm test
pnpm --filter @devflowops/finance-server test
pnpm --filter @devflowops/finance-web test
```

- 루트 명령은 Turbo를 통해 test 스크립트가 있는 패키지의 Vitest를 한 번 실행하고 종료한다. 앱별 `vitest.config.ts`에서 테스트 범위를 지정하며, 포털과 Playwright E2E는 이 명령에 포함하지 않는다. 설정 문법은 [Vitest 공식 문서](https://vitest.dev/config/)를 참고한다.
- API 테스트는 `createApp(db)`와 `app.request()`로 HTTP 포트 없이 실행하며, 사례마다 새 `:memory:` DB와 실제 SQL 마이그레이션을 사용하고 종료 후 닫는다. 기존 `FINANCE_DB_PATH`와 기본 DB는 사용하지 않는다.
- 파일 저장 검사는 OS 임시 디렉터리의 `devflowops-finance-unit-` 접두사 경로에 DB를 생성하고 같은 파일을 닫았다가 다시 연다. 검사 종료 후 연결을 닫고 디렉터리를 삭제한다. 서버 프로세스 재시작을 수행하는 검사는 아니다.
- 서버 테스트는 `tests/`에 두고 `tsconfig.test.json`으로 타입 검사한다. 서버 배포 빌드에는 포함하지 않는다. 웹 단위 테스트는 `src/`의 순수 집계 함수를 검증하며 DOM 환경은 사용하지 않는다.
- 테스트 시나리오의 현재 구현 범위는 [개발 진행 현황](DEVELOPMENT_STATUS.md), 실행 결과와 미확인 범위는 [검증 기록](#6-현재-검증-상태)을 따른다. Turbo의 기본 입력에 소스·테스트·SQL 파일이 포함되므로 변경 시 해당 패키지의 테스트 캐시를 갱신한다.

## 11. PR CI와 자동 병합

- `.github/workflows/ci.yml`은 main 대상 PR의 생성·추가 push·재개·Draft 해제, main push와 수동 실행에서 동작한다. Ubuntu 24.04에서 `.nvmrc`와 루트 packageManager 버전을 사용하고 frozen lockfile로 설치한다.
- quality 작업은 lint·타입 검사·단위/API 테스트·빌드를 순서대로 실행한다. 별도 E2E 작업은 Chromium과 OS 의존성을 설치하고 실행별 임시 DB를 사용한다. 취소되지 않은 실행은 HTML 보고서와 실패 증거를 Artifact로 7일 보관한다. 설치 실패 시 보고서가 없을 수 있다.
- main의 검증 성공 후 이어지는 이미지 발행은 [GHCR 이미지 발행](#13-ghcr-이미지-발행)을 따른다. PR의 필수 검사와 이미지 발행 권한을 구분한다.
- quality·E2E 작업은 각각 15분으로 제한하고 같은 ref의 이전 실행을 취소한다. pnpm 저장소만 캐시하며 Turbo와 브라우저 캐시는 실행 간 저장하지 않는다.
- `.github/workflows/auto-merge.yml`은 CI가 성공한 같은 저장소의 협업자 PR에 자동 병합을 적용한다. 별도 라벨이나 수동 예약은 필요 없다. Draft는 제외하며 최신 커밋이 검사한 커밋과 다르면 건너뛴다. 조건은 [결정 기록](DECISIONS.md#2026-11-14--pr-ci와-자동-병합-운영)을 따른다.
- 최초 적용은 두 워크플로를 main에 병합해야 한다. workflow_run은 기본 브랜치에 있는 워크플로로 실행되므로 최초 PR의 자동 병합은 수동으로 진행해야 할 수 있다.
- GitHub Settings의 General에서 Allow auto-merge와 squash merge를 허용한다. Rulesets에서 main 대상 Active 규칙에 PR 필수, 두 CI 작업의 성공 필수, 강제 push 차단과 삭제 차단을 설정한다. 리뷰 승인 수는 0으로 두고 bypass는 추가하지 않는다. Restrict updates는 켜지 않는다.
- 필수 검사 이름은 `Lint, types, unit tests and build`와 `Finance E2E`다. 먼저 PR CI를 한 번 실행한 뒤 GitHub Actions를 출처로 지정한다. 이 설정 전에는 CI 검사만으로 main 직접 push가 차단되지 않는다.
- 병합 작업에는 contents와 pull-requests 쓰기 권한이 필요하지만 PR 코드나 Artifact를 실행하지 않는다. 추가 개인 토큰은 사용하지 않는다. 기본 GITHUB_TOKEN으로 병합한 변경은 push 워크플로를 다시 유발하지 않을 수 있으므로 향후 배포 연결 시 트리거를 별도 검토한다.
- 실제 CI 성공·실패 차단·Draft 해제·추가 커밋·자동 병합 검증은 GitHub에서 실행 후 기록한다. 참고: [Playwright CI](https://playwright.dev/docs/ci), [GitHub 자동 병합](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/automatically-merging-a-pull-request).

## 12. OCI SSH 배포 준비

OCI는 GHCR 이미지를 받아 Compose로 실행하는 배포 대상으로 준비한다. 현재 실제 배포 워크플로는 없으며 main 이미지 발행 후 SSH 접속·원격 제어 확인을 연결했다. OCI에 self-hosted runner를 등록하거나 PR CI 실행 위치를 바꾸지 않았다.

### 접속 정보 등록

- GitHub 저장소의 Settings → Secrets and variables → Actions에서 서버 주소 `OCI_HOST`, 계정 `OCI_USER`, 포트 `OCI_SSH_PORT`를 Variables에 등록한다. SSH 기본 포트는 22다.
- 배포 전용 개인키 전체 내용은 `OCI_SSH_PRIVATE_KEY`, 신뢰할 수 있는 경로로 확인한 서버 호스트 키의 known_hosts 항목은 `OCI_SSH_KNOWN_HOSTS` Secret에 등록한다. 호스트 키 검증을 생략하지 않는다.
- 키 쌍은 로컬 PC에서 생성할 수 있다. 공개키를 OCI 접속 계정의 `~/.ssh/authorized_keys`에 추가하고 기존 접속 키는 유지한다. 개인키는 Git·이미지·문서·대화에 포함하지 않는다. 키 발급이나 등록을 이번 작업에서 수행한 것은 아니다.
- OCI 네트워크 규칙과 서버 방화벽에서 실제 runner의 SSH 접속 경로를 허용해야 한다. 배포 계정의 Docker 실행 권한과 배포 디렉터리 권한도 확인한다. Docker 권한은 호스트에 큰 권한을 주므로 필요한 계정에만 부여한다.
- GHCR 이미지가 비공개라면 별도 pull 인증을 구성한다. 공개 이미지는 익명 pull이 가능하다. 토큰 도입과 보관 방식은 실제 배포 구현 시 결정한다.

### SSH 접속 확인 실행

- main push 또는 main의 수동 CI에서 quality·E2E와 이미지 3개 발행이 모두 성공하면 `ci.yml`의 `oci-ssh-check`가 `.github/workflows/oci-ssh-check.yml`을 호출한다. 앞선 작업이 실패하면 접속하지 않고, SSH·원격 제어 실패는 CI 실패로 반영한다. PR과 main 이외의 ref에서는 접속하지 않는다.
- 접속만 별도 확인하려면 GitHub Actions에서 `OCI SSH Check` → `Run workflow` → main을 선택한다. 수동 실행과 CI 호출은 같은 접속·제어 명령을 사용한다.
- 위 Variables 3개와 Secrets 2개를 모두 등록해야 한다. 개인키는 암호 입력 없이 사용할 수 있어야 하며, known_hosts의 주소·포트는 실제 접속 대상과 일치해야 한다.
- GitHub 호스팅 Ubuntu runner에서 호스트 키 검증을 필수로 적용하고 SSH로 `whoami`, `uname -srm`을 실행한다. 원격 Bash에서 `/tmp/devflowops-ssh-check.` 접두사의 임시 파일을 생성하고 고정 문구를 기록·재조회해 일치 여부를 검사한 뒤 삭제·삭제 여부를 확인한다. 실패 시에도 종료 처리로 임시 파일 정리를 시도한다. CI 호출에 태그가 있으면 아래 이미지 배포 절차도 실행한다.
- 로그의 `OCI SSH OK`, `OCI REMOTE CONTROL OK`와 작업 성공 여부를 확인한다. 성공하면 실행 Summary에도 결과를 남긴다. 기존 Variables 3개와 Secrets 2개를 그대로 사용하며 CI 호출에는 SSH Secrets 2개와 공통 이미지 태그 입력을 명시적으로 전달한다.
- 접속 대기는 15초, 전체 작업은 15분으로 제한한다. 개인키와 known_hosts는 runner의 임시 디렉터리에 제한된 권한으로 저장하고 단계 종료 시 정리한다.

### 이어서 진행할 순서

1. 배포용 키와 GitHub 접속 정보 등록 여부를 확인하고 SSH 접속을 검증한다.
2. [GHCR 이미지 발행](#13-ghcr-이미지-발행)을 실행하고 실제 이미지 빌드·push와 Compose 기동·DB 영속성을 확인한다.
3. 발행한 이미지와 검증된 main 커밋의 OCI 배포를 연결한다. 자동 병합의 GITHUB_TOKEN 이벤트 제약을 고려해 배포 트리거를 설계한다.
4. 백업·복원·배포 전 마이그레이션 보호, HTTPS·접근 제한과 배포 후 읽기 전용 Smoke Test를 연결한다.
5. QA 결과 수집과 포털 조회를 연결한 뒤 AI 보조 분석을 확장한다. 단계별 완료 기준은 [로드맵](ROADMAP.md)을 따른다.

OCI 기본 환경과 기존 수동 SSH 접속 성공은 사용자 보고다. 에이전트가 GitHub 설정·실제 접속을 직접 확인하지 않았으며 Docker 설치·GHCR 인증·새 CI 연결의 실행 성공도 별도 확인이 필요하다. 실제 실행 조건과 Compose 명령은 [배포 안내](../deploy/README.md)를 따른다.

## 13. GHCR 이미지 발행

- 이미지 발행 후 `quality.outputs.image_tag`를 재사용 SSH 워크플로의 `image_tag` 입력으로 전달한다. 태그 형식을 검사하고 OCI 접속 계정의 `~/frontend-project/devflowops`에서 기존 Compose 파일·Docker Compose·외부 볼륨을 확인한다. 이 폴더는 미리 준비해야 한다. 배포 파일 잠금을 최대 120초 기다려 획득한 뒤 임시 환경 파일에 `IMAGE_TAG`를 반영한다. 다른 설정은 유지하며 심볼릭 링크나 일반 파일이 아닌 환경 파일은 거부한다.
- `OCI SSH Check`의 단독 수동 실행은 태그를 전달하지 않아 환경 파일을 변경하지 않는다. 배포에는 기존 OCI Variables·Secrets를 사용한다. 임시 환경 파일과 이번 CI 태그로 `config --quiet`·`pull`이 모두 성공한 뒤 환경 파일을 권한 600으로 교체하고 `up -d --wait --wait-timeout 120`·`ps`를 실행한다. Compose 파일 복사·볼륨 생성과 삭제·자동 롤백은 수행하지 않는다. 실패는 CI에 반영하며 전달한 태그와 완료 여부를 Summary에 남긴다.
- 현재 서비스에 healthcheck가 없어 `--wait` 성공은 컨테이너의 실행 상태 확인에 한정한다. HTTP·DB 준비 완료와 배포 후 QA를 증명하지 않으며 후속 Smoke Test가 필요하다. 서버 시작 시 기존 SQL 마이그레이션이 실행될 수 있고 배포 전 백업·마이그레이션 보호는 아직 미구현이다. pull 실패 시 기존 환경 파일과 컨테이너를 유지하지만 교체 도중 실패하면 일부 서비스가 바뀔 수 있으며 자동 복구하지 않는다. 환경 파일의 태그만으로 실제 실행 버전을 판정하지 않는다. 대기 동작은 [Docker Compose up](https://docs.docker.com/reference/cli/docker/compose/up/)을 따른다.
- `.github/workflows/ci.yml`의 `publish-images`는 main push 또는 main 수동 실행에서 quality·E2E가 모두 성공한 뒤 실행한다. PR과 main 이외의 수동 실행에서는 건너뛴다. 최초에는 변경을 main에 반영한 뒤 Actions의 `PR CI`를 main으로 수동 실행할 수 있다.
- Finance 웹·서버와 포털 웹을 matrix로 각각 빌드한다. QEMU와 Buildx로 `linux/amd64`, `linux/arm64`를 함께 발행한다. 각 앱 작업의 제한 시간은 30분이며, 한 앱이 실패해도 나머지 앱 작업은 계속된다. 일부 앱만 발행된 실행은 전체 배포 준비 완료로 취급하지 않는다.
- 이미지 이름은 `ghcr.io/<owner>/<repository>/<app>:YYYYMMDD-HHmmss-<커밋 SHA 앞 7자리>`이며 owner와 repository는 소문자로 변환한다. 태그의 시각은 `Asia/Seoul` 기준 KST이며, 예시는 `20261117-153025-abc1234`다. quality 작업에서 검사·빌드 성공 후 한 번 생성해 이미지 3개가 같은 태그를 사용한다. 전체 커밋 SHA는 이미지의 revision label에 유지한다.
- 앱별 Summary에 이미지 주소와 digest를 남긴다. `latest` 태그는 발행하지 않으며 Compose의 IMAGE_TAG에는 성공한 같은 커밋의 공통 이미지 태그를 사용한다.
- GHCR 로그인은 기본 `GITHUB_TOKEN`을 사용한다. `packages: write`는 발행 작업에만 부여하고 별도 PAT나 SSH Secret을 사용하지 않는다. 저장소·조직 정책에서 패키지 발행을 허용해야 하며, 같은 이름의 패키지가 이미 있으면 해당 저장소의 Actions 쓰기 접근을 확인한다. 공개 저장소라고 이미지가 자동 공개되는 것으로 가정하지 않으며 비공개 이미지의 OCI pull 인증은 후속 작업이다.
- 자동 병합의 `GITHUB_TOKEN`으로 생성된 main 변경은 push CI를 유발하지 않을 수 있다. 현재는 main 수동 CI로 발행할 수 있으며 자동 병합에서 이미지 발행까지의 무인 연결은 아직 구성하지 않았다.
- 이미지 발행 자체는 OCI에 접속하지 않으며, 모두 성공한 뒤 별도 작업으로 [SSH 접속 및 제어 확인](#12-oci-ssh-배포-준비)과 공통 이미지 태그 전달·이미지 pull·컨테이너 교체를 실행한다. Dockerfile의 target과 실행 전제는 [배포 안내](../deploy/README.md)를 따른다.
- GHCR 인증과 발행 구성은 [GitHub 공식 안내](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images)를 참고했다. 실제 실행 성공 여부는 [검증 기록](#6-현재-검증-상태)을 따른다.
