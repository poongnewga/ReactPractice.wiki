# 개발환경(development) vs 배포환경(production) 분리하기

로컬에서 개발할 때의 development 모드와

배포할 때의 production 모드를 구분해봅니다.

기본 keys.js로 관리하던 키들을 dev.js로,

production에서 사용할 환경변수들은 prod.js로 정의한 뒤,

Heroku에서 직접 환경변수들을 설정해줍니다.

keys.js에서는 서버 환경이 dev vs prod 중 어느 것인지에 따라

dev.js vs prod.js 중 택하여 작동하게 합니다.