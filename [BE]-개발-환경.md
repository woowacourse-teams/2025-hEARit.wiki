## 1. 개발 환경 구축

### Docker - MySQL 컨테이너화

- MySQL을 Docker 컨테이너로 구성하여 접속 정보(포트, 계정, DB 이름 등)를 통일한다.  
  - 이를 통해 Spring 서버와 MySQL 간의 연결 구성을 배포 환경과 동일하게 유지한다.
- `.env` 파일에 접속 정보와 보안 정보를 넣어 관리해서 공유된 `.env`만으로 바로 실행 가능한 구조를 만든다.

###  EC2

| 항목           | 값        |
|----------------|-----------|
| 인스턴스 타입  | t4g.small |
| 운영체제       | ARM 기반  |
| 스토리지       | 16GB      |

#### 인스턴스 타입 선택 기준
- 최근 메모리 사용량이 약 1.4 ~ 1.6GB 로 측정되었다.
- 따라서 개발 및 테스트 환경에 적합한 최소 사양인 `t4g.small` 인스턴스에 `2GB swap`을 추가하는 방식으로 구성한다.

#### 스토리지 확장 이유
- 기존 8GB 사용량은 6.7GB / 6.8GB로 포화 상태였다.
- 데이터, 로그, 캐시 파일 증가에 대비해 빈번한 스토리지 확장 없이 안정적인 운영을 목표로 한다.
- 따라서 16GB로 확장해 사용한다.

### S3

- 공개 접근이 필요한 파일 경로를 DB에 저장한다.
- 실제 S3 버킷 경로는 `.env` 또는 환경 변수로 관리한다.

#### 사용하는 이유 - 정적 리소스 처리

- 서버 부하 최소화를 위해서 정적 리소스는 S3에서 제공하게 한다.
- 클라이언트가 서버를 거치지 않고, S3 URL로 직접 접근하게 해서 진입 속도를 늘린다.
- 데이터베이스와 파일 저장소를 분리해서 독립적으로 관리 가능하게 한다.

## 2. 개발 서버에 서비스 띄우기

- [https://내도메인.한국](https://xn--220b31d95hq8o.xn--3e0b707e/#google_vignette) 이용
- 도메인 : hearit.o-r.kr
   - 접속 가능 페이지 : [http://hearit.o-r.kr/admin](http://hearit.o-r.kr/admin)

## 3. CI/CD

### 목적

- 코드 병합 → 테스트 → 배포 순으로 전체 과정을 자동화하고, 생산성을 높인다.
- 테스트 실패 시 배포를 자동으로 중단하여 안정성을 확보한다.

### CI 단계 in GitHub Actions [Backend CI](https://github.com/woowacourse-teams/2025-hEARit/blob/develop-be/.github/workflows/backend-prod-ci.yml)

- 목적: Pull Request에서 Test 및 Build로 코드 검증을 수행
- 트리거: `develop-be` 브랜치로 Pull Request
- 작업 내용: `./gradlew build` 명령어를 통해 빌드 테스트를 수행한다.

### CD 단계 in GitHub Actions, EC2 [Backend CD to EC2](https://github.com/woowacourse-teams/2025-hEARit/blob/develop-be/.github/workflows/backend-prod-cd.yml)

- 목적: develop-be에 merge된 코드를 EC2 서버에 자동 배포 및 실행
- 트리거: `develop-be` 브랜치로 Push
- 작업 내용: GitHub Actions 서버에서 Build 후 EC2 (self-hosted runner) 에서 파일 다운로드 및 스크립트 실행

### 세부 CD 흐름

1. Gradle `bootJar` 명령어로 `.jar` 파일을 빌드한다.
2. 빌드된 `.jar` 파일을 GitHub Actions의 artifact로 업로드한다.
3. EC2 인스턴스에 등록된 self-hosted runner는 Github Actions에 지속적으로 polling 요청을 하여 대기중인 job이 있는지 확인하고, 작업이 할당되면 수행한다.
4. self-hosted runner는 Github Action에 업로드된 `.jar` 파일을 다운로드한다.
5. 배포 스크립트를 실행하여 기존 애플리케이션을 종료하고 새로운 `.jar` 파일을 실행한다.

<div align="center">
  <img src="https://github.com/user-attachments/assets/863de6fd-fc09-4bd5-8ef1-e633d548c099" width="1000"/>
</div>

