# Spring, stomp 라이브러리를 이용해 WebSocket 구현에 대한 기술서입니다.

## 백엔드
1. Gradle 추가
```java
compile('org.springframework.boot:spring-boot-starter-websocket')
compile("org.webjars:sockjs-client:1.1.2")
compile("org.webjars:stomp-websocket:2.3.3")
```