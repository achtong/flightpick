---
name: create-api
description: 프로젝트 규칙에 따라 REST API를 구현한다.
---

---
name: create-api
description: 기존 멀티모듈 프로젝트의 구조와 개발 규칙에 따라 Kotlin Spring Boot REST API를 구현한다.
---

# API 개발 절차

1. 요청받은 기능과 대상 모듈을 확인한다.
2. 기존 모듈 및 패키지 구조와 AGENTS.md를 확인한다.
3. 기존 Entity와 Repository를 확인하고 재사용한다.
4. 기능명을 기준으로 계층별 하위 패키지를 생성한다.
5. Request, Response DTO를 작성한다.
6. Service 인터페이스와 ServiceImpl 구현체를 분리하여 작성한다.
7. ServiceImpl에 비즈니스 로직을 구현한다.
8. Controller에 REST API를 구현한다.
9. Validation 및 공통 예외 처리를 적용한다.
10. 테스트 코드를 작성한다.
11. 대상 모듈의 Gradle 빌드 및 테스트를 실행한다.

# 패키지 구조 규칙

- Controller, Service, DTO는 기능별 하위 패키지로 분리한다.
- 기능별 패키지명은 영문 소문자로 작성한다.
- 동일한 기능은 각 계층에서 동일한 하위 패키지명을 사용한다.
- Service 인터페이스와 ServiceImpl 구현체는 동일한 기능 패키지에 위치시킨다.
- 기존 기능의 패키지가 존재하면 새로 생성하지 않고 재사용한다.
- Entity와 Repository는 기존 프로젝트 구조를 유지한다.

## 패키지 구조 예시

flightsearch 기능을 구현하는 경우:

- controller/flightsearch/FlightSearchController.kt
- service/flightsearch/FlightSearchService.kt
- service/flightsearch/FlightSearchServiceImpl.kt
- dto/flightsearch/FlightSearchRequest.kt
- dto/flightsearch/FlightSearchResponse.kt

위 구조는 예시이며, 실제 기능명에 맞게 패키지명과 클래스명을 변경한다.

# 구현 규칙

- Kotlin 및 Spring Boot를 사용한다.
- 생성자 주입을 사용한다.
- Controller는 Service 인터페이스에 의존한다.
- Service 인터페이스에는 기능에 필요한 메서드를 선언한다.
- ServiceImpl은 Service 인터페이스를 구현하고 @Service를 적용한다.
- 비즈니스 로직은 ServiceImpl에서 처리한다.
- 필요한 트랜잭션은 ServiceImpl에서 관리한다.
- Entity를 API 응답으로 직접 반환하지 않는다.
- common-module의 공통 기능 및 예외 처리를 우선 재사용한다.
- 불필요한 Entity, Repository 및 DTO를 생성하지 않는다.
- 요청과 관련 없는 기존 코드는 수정하지 않는다.

# 작업 완료 후 보고

- 생성 및 수정한 파일 목록
- 구현한 API Endpoint
- 주요 비즈니스 로직
- 테스트 및 빌드 결과
- 추가 확인이 필요한 사항
-