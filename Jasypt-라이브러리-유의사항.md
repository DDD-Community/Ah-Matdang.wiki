## Jasypt?

현재 서버에서 사용하는 민감한 값(변수)들에 대해서 암호화를 진행하기 위한 전략중 `Jasypt`를 활용하게 되었습니다.

물론 `AWS Secret Manager`나 환경변수를 사용할 수도 있지만 Jasypt가 꾸준히 업데이트 되는 라이브러리이기에 지속적으로 활용해왔습니다.

하지만 현재 `Spring boot 3.x^` 버전에서 Jasypt 사용시 오류가 발생합니다.

Encrypt,Decrypt, StringUtil 등등

## Trouble Shooting

문제 해결은 생각보다 간단합니다. 현재 fix된 최신 버전이 `3.0.5` 버전이기에 라이브러리를 새로 import하여 build 해주면됩니다.

저는 이걸로 2시간을 날렸지만, 이 글을 보시는 분들은 반드시 시간을 아끼시길바라며,,

## Reference
Spring Boot 3 로 버전이 올라가면서, AutoConfiguration 의 설정 추가, Test 에서의 @LocalServerPort가 Test Package 로 이동후 `DefaultPropertyResolverTest`에 미리 정의된 port 사용으로 해결한것으로 보입니다.

- [Github](https://github.com/ulisesbocchio/jasypt-spring-boot/releases/tag/jasypt-spring-boot-parent-3.0.5)
![img](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FFsGpF%2FbtsJEUukl6B%2FYxhltu5DzakMr71Xz9xDMK%2Fimg.png)
