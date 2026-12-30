# Action

## 진행 과정
<!-- 시간순으로 쓴다. 날짜를 붙인다. -->

### 2026-12-30
**Sub 흐름 제안과 첫 결정 (끝)**

TL이 Sub 흐름과 결정 등급을 제안했고, 개발자님이 Core 서버 스택, 첫 로그인 방식, 첫 소셜 로그인을 정한 뒤 Scribe와 Task Analyst를 열라고 했다.

- 제안한 흐름: Scribe, Task Analyst, Adversarial Review(1회와 반영 확인 1회), Human QA(개발자님이 결정 문서를 읽고 확인). Builder와 AI QA는 구현이 없어 해당 없다.
- 제안한 등급
  - 무거운 결정: 로그인 도구, 회원 번호를 만드는 방법, 챗봇 연결 방식
  - 가벼운 결정: 첫 로그인 방식
- TL이 이 흐름과 등급대로 열지 물었고, 개발자님은 열라고 답했다. 등급만 따로 언급한 말은 없었다.

개발자님 결정 원문:

1. 스택
   > 나는 Core System의 경우는 Kotlin, Spring Boot로 서버를 구축하고자 한다. 물론 다른 서비스들의 서버는 다른 것으로 할 예정이긴 하다. 이 이유는 내가 익숙한 언어라서 중요한 서버는 이렇게 관리하고자 하고 이 시스템의 경우는 안정적이여야 하여 spring boot를 선택했다. 그리고 kotlin, springboot에서 쓸수 있는 다양한 도구가 있었다.
2. 로그인 방식
   > 첫 로그인은 소셜 로그인으로만 허용하겠다.
3. 첫 소셜 로그인과 진행
   > 구글 하나로 시작하고 Scribe와 Task Analyst를 열어라

**아직 정해지지 않은 것**

- 로그인 도구. 후보는 Spring Security + Spring Authorization Server, Keycloak, 외부 로그인 서비스다.
- 회원 번호를 만드는 방법.
- 챗봇 연결 방식. 두 마스터의 합의안이 있고, 개발자님의 확정 원문은 아직 받지 않았다.
- 카카오 로그인 추가. TL은 외부 사용자를 받기 전에 더하자고 제안했고, 개발자님의 결정은 없다.

**Task Analyst 조사 (끝)**

Task Analyst가 로그인 도구 네 가지(Core 안의 Spring Authorization Server, Keycloak, Amazon Cognito, Auth0), 회원 번호를 만드는 방법, 구글에서 받을 정보와 절차를 공식 문서로 조사했다. 이어서 TL이 Adversarial Review를 열었다.

- 근거 파일: `조사/로그인 도구 비교.md`. 리뷰 뒤 고칠 수 있고, 아직 push되지 않아 공개되지 않았다.
- 조사의 추천(결정 아님)
  - 도구: Core 안에 Spring Authorization Server를 넣는다. 순위는 Spring Authorization Server, Keycloak, Cognito, Auth0.
  - 회원 번호: Core가 가입 때 무작위 번호(UUID v4)를 만들어 챗봇에 주는 `sub`에 넣고, 구글 식별자는 별도 표에서 연결한다. 이메일이 같다는 이유로 계정을 자동으로 합치지 않는다.
- 한계: 실제로 만들어 돌려 보지 않았다. 드는 시간은 모두 사람 개발자 기준의 (추정)이며 리뷰에서 다시 본다.
- 확인된 것: Spring Security에 구글 설정이 기본으로 들어 있다는 점을 [공식 소스](https://github.com/spring-projects/spring-security/blob/7.2.1/config/src/main/java/org/springframework/security/config/oauth2/client/CommonOAuth2Provider.java)로 확인했다.
- 이번 단계에는 개발자님의 결정이 없다. 로그인 도구와 회원 번호를 만드는 방법은 아직 미정이다.

**Adversarial Review (끝)**

리뷰 1회를 했다. 판정은 「통과」, 개발자님께 올릴 지적은 0개, TL이 처리할 것은 8개였다. TL이 `조사/로그인 도구 비교.md`에 반영했고, 재확인은 맡기지 않았다. 이 파일은 아직 공개되지 않았다.

리뷰에서 나온 중요한 것 두 가지:
- 구글 로그인과 로그인 서버를 함께 쓰면 ID 토큰 발급이 실패하는 알려진 오류가 있고, 공개된 우회 코드가 있다. [Spring Security 이슈 19140](https://github.com/spring-projects/spring-security/issues/19140)은 2026-12-30 확인 때 열려 있었고, 우회는 돌려 보지 않았다.
- 회원 번호는 새 도구가 기존 번호를 `sub`로 내보낼 수 있을 때만 유지된다.

### 2026-12-31
**로그인 도구와 로그인 화면 결정 (끝)**

개발자님이 Top Master 세션에서 정했고, Top Master가 TL에 원문을 전했다.

> 로그인 화면은 절충안으로, 로그인 도구는 1번 Spring으로 확정하고, 이 결정을 챗봇 마스터, Core 마스터, T-18 TL에게 전할 것이다.

- 로그인 도구: Spring Authorization Server를 Core 안에 넣는다.
- 로그인 화면: [구글로 계속하기]를 누르면 Core를 거쳐 바로 구글로 갔다가 챗봇으로 돌아온다. 공통 로그인 화면은 둘째 로그인 수단이 생길 때 만든다.
- 합의안 1번을 이에 맞게 `situation&task.md`에서 고쳤다.
- 회원 번호를 만드는 방법은 아직 미정이다. TL이 이어서 여쭙는다.

## 시도했다가 버린 것
<!-- 무엇을 해 봤고 왜 그만뒀는지 -->
- 이메일·비밀번호 가입은 첫 버전에서 뺐다. 첫 로그인은 소셜 로그인만 허용하기로 했기 때문이다.

- Supabase Auth는 로그인 도구 비교에서 뺐다. 로그인 서버 기능이 베타이고 동의 화면을 직접 만들어야 한다.

- 2026-12-31: Keycloak, Amazon Cognito, Auth0는 고르지 않았다. 이유는 로그인 도구 결정 문서에 있다.

## 막힌 점과 해결
<!-- 무엇에서 막혔고 어떻게 풀었는지 -->
- 2026-12-30: 조사 세션이 네트워크 오류로 한 번 끊겼고, 이어서 끝냈다.

## 결정 문서
<!-- 이 티켓에서 쓴 "~한 이유.md" 링크 -->
- [Core 서버를 Kotlin과 Spring Boot로 만드는 이유](<Core 서버를 Kotlin과 Spring Boot로 만드는 이유.md>)
- [첫 로그인을 구글 소셜 로그인 하나로 시작하는 이유](<첫 로그인을 구글 소셜 로그인 하나로 시작하는 이유.md>)
- [로그인 도구로 Spring Authorization Server를 고른 이유](<로그인 도구로 Spring Authorization Server를 고른 이유.md>)
- [첫 버전에 Core 로그인 화면을 두지 않고 바로 구글로 보내는 이유](<첫 버전에 Core 로그인 화면을 두지 않고 바로 구글로 보내는 이유.md>)
