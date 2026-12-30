# Core 서버를 Kotlin과 Spring Boot로 만드는 이유

## 배경
WellGrove Core는 여러 서비스가 함께 쓰는 회원·로그인 서버다. 티켓을 발급할 때는 기술 스택이 정해지지 않았고, 2026-12-30 개발자님이 Core의 스택을 정했다.

## 검토한 선택지
다른 언어나 프레임워크와 비교한 과정은 없었다. 개발자님이 Kotlin과 Spring Boot를 직접 지정했다.

## 결정
WellGrove Core 서버는 Kotlin과 Spring Boot로 만든다.

개발자님 원문(2026-12-30):

> 나는 Core System의 경우는 Kotlin, Spring Boot로 서버를 구축하고자 한다. 물론 다른 서비스들의 서버는 다른 것으로 할 예정이긴 하다. 이 이유는 내가 익숙한 언어라서 중요한 서버는 이렇게 관리하고자 하고 이 시스템의 경우는 안정적이여야 하여 spring boot를 선택했다. 그리고 kotlin, springboot에서 쓸수 있는 다양한 도구가 있었다.

## 이유
- 개발자님에게 익숙한 언어라서, 중요한 서버를 이것으로 관리하고자 한다.
- Core는 안정적이어야 해서 Spring Boot를 골랐다.
- Kotlin과 Spring Boot에서 쓸 수 있는 도구가 다양하다.

## 버린 선택지와 이유
비교한 선택지가 없어 해당 없다.

## 영향
- 이 결정은 Core에만 적용한다. 다른 서비스의 서버는 다른 스택으로 할 예정이다.
- 로그인 도구는 2026-12-31에 [Spring Authorization Server](<로그인 도구로 Spring Authorization Server를 고른 이유.md>)로 정했다.
