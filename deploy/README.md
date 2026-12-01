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

- 이미지 이름은 `compose.yaml`에 고정하고 세 서비스의 공통 태그는 `.env`의 `IMAGE_TAG`로 지정한다. 값이 없거나 비어 있으면 Compose가 실패한다. main CI에서 이미지 3개 발행 후 SSH로 태그를 전달한다. 전달 경계는 [개발 가이드](../docs/DEVELOPMENT_GUIDE.md#13-ghcr-이미지-발행)를 따른다.
- Finance 서버 이미지는 `FINANCE_HOST=0.0.0.0`과 포트 3001로 컨테이너 내부에서 수신한다. 로컬 개발의 기본 수신 주소는 `127.0.0.1`로 유지한다.
- 웹 포트는 호스트의 `127.0.0.1:8080`과 `127.0.0.1:8081`에만 연결한다. 공개 접근은 HTTPS와 접근 제한을 정한 뒤 별도 연결한다. API 포트는 호스트에 공개하지 않는다.
- SQLite의 저장 경로와 외부 볼륨 준비는 아래 절차를 따른다. 초기에는 데모 데이터만 사용하며 백업·복원과 배포 시 마이그레이션 보호 절차는 후속 작업이다.
- Finance와 포털은 서버에 이미 준비한 외부 네트워크 `dev-flow-ops`를 함께 사용한다. Compose의 `finance`와 `platform`은 같은 외부 네트워크를 참조하는 키이며 네트워크를 생성하지 않는다. platform-server는 실행 코드가 없어 포함하지 않았다. depends_on은 시작 순서만 정하며 API 준비 완료를 보장하지 않는다.

## Finance DB 외부 볼륨 준비

Compose의 `finance-data`는 OCI 호스트의 `devflowops-finance-data` named volume을 참조한다. Finance 서버만 `/data` 전체에 연결하며 DB 파일은 `/data/finance.db`에 저장한다. 웹 서비스에는 데이터 볼륨을 연결하지 않는다.

기존 서버가 있다면 컨테이너의 Mounts에서 `/data`에 연결된 볼륨 이름을 먼저 확인한다. 이전 기본 이름은 `devflowops_finance-data`일 수 있다. 이름이 다르면 데이터가 자동 이전되지 않으므로 기동 전에 백업과 이전 절차를 마련한다. 기존 볼륨을 삭제하거나 빈 볼륨으로 교체하지 않는다.

첫 배포이며 보존할 기존 DB가 없다면 OCI 호스트에서 한 번 생성한다.

```bash
docker volume create devflowops-finance-data
docker volume inspect devflowops-finance-data
```

`external: true`이므로 볼륨이 없으면 Compose 기동이 실패한다. `down --volumes`는 이 외부 볼륨을 삭제하지 않지만 직접적인 볼륨 삭제나 OCI 디스크 손실까지 막지는 않는다. 이 설정은 별도 디스크나 백업을 생성하지 않는다. 동작 기준은 [Docker Compose 볼륨 문서](https://docs.docker.com/reference/compose-file/volumes/)를 따른다.

최초 기동 시 이미지의 `node` 사용자가 `/data`에 쓸 수 있는지 확인한다. 기존 볼륨의 소유권은 이미지의 `/data` 권한 변경만으로 수정되지 않는다. 권한 오류가 있으면 볼륨 소유권과 이미지 사용자 UID·GID를 확인한 뒤 조정한다.

## 이미지 태그 설정과 실행

저장소에서는 `deploy/.env.example`을 `deploy/.env`로 복사한다. 예시는 앞서 GHCR에서 확인한 버전이며 배포할 이미지 3개의 발행 결과를 확인해 `IMAGE_TAG`를 지정한다.

```bash
cp deploy/.env.example deploy/.env
```

저장소 루트에서는 환경 파일 경로를 명시해 구성을 확인한다. 이 명령은 실제 이미지·볼륨 존재 여부나 쓰기 권한을 확인하지 않는다.

```bash
docker compose --env-file deploy/.env -f deploy/compose.yaml config --quiet
```

OCI의 `~/frontend-project/devflowops`에 최신 `compose.yaml`을 미리 복사하고 외부 DB 볼륨을 준비한다. CI는 기존 SSH 계정으로 이 경로에서 배포한다. Docker Compose의 `--wait` 지원과 Docker 실행 권한, `flock`, 이미지 pull 권한이 필요하다. Compose 파일은 자동 복사하지 않는다. 수동 실행은 아래 순서를 따르며 셸의 `IMAGE_TAG`가 `.env`보다 우선하므로 실행 환경도 확인한다.

```bash
cd ~/frontend-project/devflowops
docker compose config --quiet
docker compose pull
docker compose up -d --wait --wait-timeout 120
```

실제 기동은 이미지와 위 실행 조건을 준비한 뒤 진행한다. `.env`는 Git에서 제외하며 예시 파일만 추적한다. [Docker Compose 서비스 정의](https://docs.docker.com/reference/compose-file/services/)를 기준으로 작성했다.

SSH 접속 정보 등록과 배포 준비 순서는 [개발 가이드](../docs/DEVELOPMENT_GUIDE.md#12-oci-ssh-배포-준비), DB 저장 방향은 [결정 기록](../docs/DECISIONS.md#finance-db-볼륨-기준)을 따른다.
