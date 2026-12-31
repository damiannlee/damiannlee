# Minseok Lee

여행 동행 앱 만나쥬의 서버를 맡고 있습니다. 느린 곳이 보이면 고치기 전에 먼저 재 봅니다.

## 프로젝트

- **[만나쥬](https://github.com/dogGetDrunk/meetjyou-backend)**: 여행 같이 갈 사람을 찾는 앱 (출시 준비 중)
    - Kotlin과 Spring Boot로 서버를 만들고 있습니다.
    - 부하 테스트로 병목을 찾아 하나씩 고쳤고, 버티는 부하가 약 3.3배로 늘었습니다.
    - 왜 이렇게 만들었고 무엇을 버렸는지는 [설계 기록](https://github.com/dogGetDrunk/meetjyou-backend/tree/main/docs/adr)에 적어 둡니다.
- **교육 시설 수강 관리** (비공개)
    - 결제 한 건을 시트 세 곳에 옮겨 적던 일을 결제 확정 한 번으로 줄였습니다.
    - 2026년 11월부터 직원들이 쓰고 있습니다.
- **mortar** (비공개)
    - AI가 코드를 짤 때 테스트 작성, 구현, 검증을 서로 다른 세션에 나눠 맡기는 도구입니다.
    - 코드는 대부분 AI와 함께 쓰고, 무엇을 만들고 어떻게 나눌지는 제가 정합니다.

## 만나쥬 부하 테스트

| 고친 것 | 1초에 버티는 화면 동작 수 |
|---|---:|
| 고치기 전 | 8.86 |
| [채팅이 DB를 오가는 횟수 줄이기](https://github.com/dogGetDrunk/meetjyou-backend/pull/364) | 10.86 |
| [모집글 목록을 두 단계로 나눠 조회](https://github.com/dogGetDrunk/meetjyou-backend/pull/370) | 22.03 |
| [채팅 처리 스레드 따로 두기](https://github.com/dogGetDrunk/meetjyou-backend/pull/371) | 29.07 |

위에서부터 차례로 고치며 잰 값입니다. 재는 방법과 전체 결과는 [보고서](https://github.com/dogGetDrunk/meetjyou-backend/blob/main/docs/loadtest/improvement-loop-report.md)에 있습니다.
