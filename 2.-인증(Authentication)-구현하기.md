# 인증(Authentication) 구현하기

웹사이트의 필수 기능이라고 할 수 있는 인증 기능을 단순히 구현하는 것이 아니라,

OAuth를 활용하여 Google 로그인을 구현해봅니다.

사용하는 오픈소스 라이브러리는 다음과 같습니다.

- passport
- passport-google-oauth20
- cookie-session

인증 데이터를 저장하기 위해 Mongodb를 사용합니다.

편리한 사용을 위해 mongoose도 함께 사용합니다.
