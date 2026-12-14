---
name: create-batch
description: Spring Batch 기반의 데이터 수집, 가격 추적,
  정기 작업 및 배치 장애 복구 기능을 구현할 때 사용한다.
---

# Batch Development Rules

1. 기존 Job 및 Step 구조를 확인한다.
2. Chunk 또는 Tasklet 사용 여부를 결정한다.
3. JobParameters를 설계한다.
4. Reader, Processor, Writer의 역할을 분리한다.
5. 외부 API 호출 횟수 제한을 고려한다.
6. Retry 및 Skip 정책을 검토한다.
7. 배치 실패 시 재시작 가능하도록 설계한다.
8. 중복 실행 및 중복 데이터 적재를 방지한다.cd
9. Kafka 이벤트 발행 시 데이터 정합성을 검토한다.
10. 배치 실패 및 재시작 테스트를 작성한다.