---
name: secure-coding
description: Analyze and improve security vulnerabilities in the existing Kotlin and Spring Boot project, including authentication, authorization, input validation, API security, and sensitive data protection.
---

# Secure Coding

## Objective

기존 프로젝트의 보안 취약점 및 누락된 보안 설정을 점검하고 개선한다.

## Workflow

1. 루트 및 대상 모듈의 AGENTS.md를 확인한다.
2. 프로젝트의 인증 방식과 Spring Security 설정을 분석한다.`
3. Controller, Service, Repository, Filter, Config 및 DTO를 점검한다.
4. 발견된 취약점을 Critical, High, Medium, Low로 분류한다.
5. 취약점의 발생 위치, 원인, 영향 및 개선 방안을 정리한다.
6. 기존 아키텍처를 유지하면서 보안 취약점을 수정한다.
7. 정상 요청 및 비정상 요청에 대한 테스트를 추가한다.
8. 빌드 및 테스트를 실행한다.
9. 변경된 파일과 개선 결과를 보고한다.

## Security Checklist

- JWT 검증 누락
- 인증 및 인가 우회
- IDOR 및 리소스 소유권 검증 누락
- SQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Server-Side Request Forgery (SSRF)
- 과도한 CORS 허용
- 민감정보 하드코딩 및 로그 노출
- 입력값 검증 누락
- Rate Limiting 미적용
- 보안 헤더 누락
- 예외 응답을 통한 내부 정보 노출
- 외부 API 타임아웃 누락
- 취약한 라이브러리 의존성

## Constraints

- 기존 비즈니스 로직을 최대한 유지한다.
- 기존 SecurityFilterChain 및 JWT Filter를 우선 활용한다.
- 불필요한 의존성 및 Filter를 추가하지 않는다.
- 인증 방식을 임의로 변경하지 않는다.
- 보안 검증을 우회하여 테스트를 통과시키지 않는다.
- 대규모 구조 변경이 필요한 경우 먼저 개선 방안을 보고한다.
- 검증하지 못한 항목은 해결된 것으로 보고하지 않는다.