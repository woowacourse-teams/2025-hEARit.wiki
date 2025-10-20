## 기술 스택 선택

구분 | 사용 기술
-- | --
Language | Java 21
Framework / Library | Spring Boot 3.5.3, Spring Security, JPA, JWT, Lombok
Database | MySQL, H2
Infra | AWS EC2, S3, Docker, Nginx
Build Tool | Gradle
CI/CD | GitHub Actions(Self-hosted Runner)
Test | JUnit 5, AssertJ, RestAssured, MockMvc, Mockito
Logging | Log4j2, Promtail
Document | Swagger, Spring REST Docs
Monitoring / Observability | Grafana, Prometheus, Loki, Tempo, Node Exporter, Mysqld Exporter
Security / Auth | JWT, HTTPS

## 1. Language

### JAVA 21

- 4인이 협업해야하므로 유지보수에 용이하고, 가독성이 좋은 객체지향 언어를 선택했다.
- 또한, 객체지향 언어 중 팀원이 전부 익숙하고, 경험이 가장 많은 자바를 선택했다.
- JAVA 24 버전은 2개월(~2025.09) 뒤에 자바의 지원이 종료된다.
- 따라서 6개월 이후에도 서비스가 지속될 가능성이 높고, 기존에 작성된 프로젝트가 없으므로 가장 최신 버전이자 최소 8년간(~ 2031.09) 보안 업데이트, 버그 수정이 지원되는 JAVA 21(LTS)을 선택했다.

## 2. Framework / Library

### Spring Boot 3.5.3

- 서버 개발에서, 스프링이 제공해주는 기술(DI, AOP, IoC)들을 이용해 비즈니스 로직에 집중하고자한다.
- 스프링은 많은 설정과 구성이 필요하므로, 스프링 부트를 이용해 초기 설정 과정을 최소화하여 빠르게 개발하고자 한다.

### JPA

- 객체지향 언어인 Java와 JPA를 사용함으로서 SQL이 아니라 객체 기준으로 쿼리를 작성할 수 있다. 
- 따라서 관계(Relation) 중심이 아닌, 객체(Object) 중심으로 설계하도록 돕는다.

### Lombok

- 보일러 플레이트 코드를 줄임으로써 코드가 간결해지고, 핵심 로직에 집중하고자 한다.
- 필드 변경 시 코드 변동성을 최소화한다.

## 3. Database

### RDB

- 팟캐스트 메타데이터, 회원, 댓글 좋아요 북마크 등은 명확한 타입과 관계를 가지므로 데이터의 정합성과 일관성을 보장할 수 있는 RDB를 선택했다.
- 비정형 데이터인 대본(txt), 팟캐스트 음성(mp3) 등은 파일로 따로 저장할 예정이다.

### MySQL

- 관계가 복잡하지 않고, 단순 조회(팟캐스트 듣기)쿼리가 많으므로 단순 조회 성능이 우수한 MySQL을 선택했다.
- 팀원 전원이 MySQL을 사용해본 경험이 있어, 빠르게 개발할 수 있다.
- 오픈 소스 DBMS로 비용없이 사용할 수 있다.


### 단위 테스트 : H2 Database

- Database 단위테스트로 query가 의도한 대로 동작하는지 확인하고자 한다.
- 가볍고 빠르게 단위 테스트를 할 수 있고, 테스트마다 독립적인 환경을 구성할 수 있어 H2 DB를 선택했다.

### 통합 테스트 : MySQL (TestDB)

- 통합 테스트로 코드를 신뢰하고 의도한 대로 동작하는지를 확인하고자 한다.
- 실제 환경과 최대한 동일한 환경을 구성하여 테스트하기 위해 MySQL을 선택했다.

## 4. Infra

### S3

- 팟캐스트 음성, 대본은 대체로 용량이 크기 때문에 확장성이 높고 대용량 파일 저장에 최적화되어 있는 S3를 선택했다.
- S3는 접근 제어 및 공개 설정이 유연해 사용자 기반 파일 서비스에 적합하다.

### Docker

- 개발, 테스트, 배포 환경을 각 팀원마다 일관성 있게 유지할 수 있다.
- API KEY나 DB 등 팀원 간 개발 환경 통일을 위해 채용한다.
- 데이터의 확장성을 고려해 서버를 추가하거나 줄이는 등의 확장이 유연하다.

## 5. Build Tool

### Gradle

- Gradle은 Groovy 또는 Kotlin 기반의 DSL을 사용하기에  XML 기반의 구조를 사용하는 Maven에 비해 상대적으로 가독성이 높다.
- 항상 전체 프로젝트를 순차적으로 빌드하는 Maven과 다르게 Gradle은 빌드 캐시, 등을 지원해 빌드 속도가 더 빠르기에 선택했다.

## 6. Test

### JUnit5

- JUnit4에 비해 다양한 애노테이션(@BeforeEach, @AfterEach, @Nested 등)을 지원해 더 유연하다.
- 스프링 부트 2.2 버전 이상부터 spring-boot-starter-test 의존성에 JUnit 5가 기본적으로 포함되어 있고 스프링 공식 문서도 모두 JUnit 5 예제를 중심으로 제공되어 테스트 도구로 선택했다.

### RestAssured

- RestAssured는 실제 클라이언트가 HTTP 요청을 보내는 방식과 유사하게 테스트를 수행할 수 있다.
- 테스트 코드 작성 시 가독성이 높은 BDD 스타일을 사용하기로 팀 내 컨벤션을 정했고 RestAssured는 given-when-then 구조의 BDD 스타일 문법을  지원하기 때문에 HTTP 통합 테스트 도구로 선택했다.

## 7. 문서화

### Swagger

- 요구사항 빈번하게 변경되는 개발 초기에 빠르게 API 문서에 반영할 수 있다.
- Swagger에서 쉽게 API를 호출할 수 있어서, 프론트와의 협업에 편리하다.