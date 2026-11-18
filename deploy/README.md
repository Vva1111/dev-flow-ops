# 이미지 발행과 Compose 배포 준비

`Dockerfile`은 Finance 웹·서버와 포털 웹의 이미지를 구성하고, `compose.yaml`은 OCI 실행을 위한 배포 골격이다. 현재 구현 상태는 [개발 진행 현황](../docs/DEVELOPMENT_STATUS.md), GHCR 발행 트리거와 실행 방법은 [개발 가이드](../docs/DEVELOPMENT_GUIDE.md#13-ghcr-이미지-발행)를 따른다. 실제 이미지 빌드·push 성공과 컨테이너 실행을 확인한 결과는 [검증 기록](../docs/DEVELOPMENT_GUIDE.md#6-현재-검증-상태)에 별도로 남긴다.

## 이미지 구성

- 저장소 루트를 Docker 빌드 컨텍스트로 사용한다. `APP`은 `finance-web`, `finance-server`, `platform-web` 중 하나이며 웹은 `web`, 서버는 `server` target으로 빌드한다.
- Node 버전은 CI에서 `.nvmrc`를 읽어 `NODE_VERSION`으로 전달한다. pnpm은 루트 packageManager의 버전을 설치하고 frozen lockfile로 의존성을 설치한다. Dockerfile의 기본 Node 버전도 `.nvmrc` 변경 시 함께 갱신한다.
- 웹 이미지는 앱의 빌드 결과와 Nginx 설정만 포함한다. SPA 경로는 `index.html`로 처리하고 Finance의 `/api/` 요청은 경로를 유지해 `finance-server:3001`로 전달한다. Finance 웹은 해당 서비스 이름을 해석할 수 있는 네트워크에서 실행해야 한다.
- 서버 이미지는 빌드된 JavaScript, SQL 마이그레이션과 운영 의존성을 포함한다. pnpm의 `deploy --legacy --prod`로 의존성을 분리하며, root 대신 node 계정으로 실행한다. `/data`를 해당 계정이 쓸 수 있게 준비한다.
- `.dockerignore`는 필요한 파일만 허용하고 개인키·환경변수 파일·실사용 DB·로컬 빌드 결과 등을 제외한다. 서버 이미지는 DB 파일을 포함하지 않으며 실행 시 별도 볼륨을 사용한다.
- 빌드·push는 [Docker 공식 안내](https://docs.docker.com/build/ci/github-actions/push-multi-registries/), 운영 의존성 분리는 [pnpm 10 deploy 안내](https://pnpm.io/10.x/cli/deploy)를 기준으로 구성했다.

## Compose 실행 전제

- `FINANCE_WEB_IMAGE`, `FINANCE_SERVER_IMAGE`, `PLATFORM_WEB_IMAGE`에 실제 이미지의 커밋 태그 또는 digest를 환경변수로 지정한다. 이미지가 준비되지 않은 상태에서 예시 값을 넣고 기동하지 않는다.
- Finance 서버 이미지는 `FINANCE_HOST=0.0.0.0`과 포트 3001로 컨테이너 내부에서 수신한다. 로컬 개발의 기본 수신 주소는 `127.0.0.1`로 유지한다.
- 웹 포트는 호스트의 `127.0.0.1:8080`과 `127.0.0.1:8081`에만 연결한다. 공개 접근은 HTTPS와 접근 제한을 정한 뒤 별도 연결한다. API 포트는 호스트에 공개하지 않는다.
- SQLite는 `finance-data` 볼륨의 `/data/finance.db`에 저장한다. 초기에는 데모 데이터만 사용하며 볼륨을 지우는 `down --volumes`는 데이터를 삭제하므로 사용하지 않는다. 백업·복원과 배포 시 마이그레이션 절차는 후속 작업이다.
- Finance와 포털은 별도 네트워크를 사용한다. platform-server는 실행 코드가 없어 포함하지 않았다. depends_on은 시작 순서만 정하며 API 준비 완료를 보장하지 않는다.

저장소 루트에서 실제 이미지 환경변수를 준비한 뒤 구성을 확인한다.

```bash
docker compose -f deploy/compose.yaml config --quiet
```

실제 기동은 이미지와 위 실행 조건을 준비한 뒤 진행한다. [Docker Compose 서비스 정의](https://docs.docker.com/reference/compose-file/services/)를 기준으로 작성했다.

SSH 접속 정보 등록과 배포 준비 순서는 [개발 가이드](../docs/DEVELOPMENT_GUIDE.md#12-oci-ssh-배포-준비), DB 저장 방향은 [결정 기록](../docs/DECISIONS.md#2026-11-14--compose와-db-저장-방향)을 따른다.
