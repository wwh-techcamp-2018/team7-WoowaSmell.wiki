# Spring, stomp 라이브러리를 이용해 WebSocket 구현에 대한 기술서입니다.

## 백엔드
1. Gradle 추가
```java
compile('org.springframework.boot:spring-boot-starter-websocket')
compile("org.webjars:sockjs-client:1.1.2")
compile("org.webjars:stomp-websocket:2.3.3")
```

2. WebSocketConfig 파일 생성
```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic", "/queue");
        registry.setApplicationDestinationPrefixes("/");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("room1").getRoomName()).addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
    }
}
```

3. Interceptor 클래스 생성
```java
public class HttpHandshakeInterceptor implements HandshakeInterceptor {

    @Override
    public boolean beforeHandshake(ServerHttpRequest request, ServerHttpResponse response, WebSocketHandler wsHandler,
                                   Map attributes) {
        if (request instanceof ServletServerHttpRequest) {
            ServletServerHttpRequest servletRequest = (ServletServerHttpRequest) request;
            HttpSession session = servletRequest.getServletRequest().getSession();
            attributes.put(SESSION, session);
        }
        return true;
    }

    @Override
    public void afterHandshake(ServerHttpRequest request, ServerHttpResponse response, WebSocketHandler wsHandler,
                               Exception ex) {
    }
}
```

4. Message Controller 클래스 생성
```java
@Controller
public class ChatController {

    @MessageMapping("info")
    @SendToUser("/queue/info")
    public String info(String message, SimpMessageHeaderAccessor messageHeaderAccessor) {
        User talker = messageHeaderAccessor.getSessionAttributes().get(SESSION).get(USER_SESSION_KEY); 
        return message;
    }

    @MessageMapping("chat")
    @SendTo("/topic/message")
    public String chat(String message, SimpMessageHeaderAccessor messageHeaderAccessor) {
        User talker = messageHeaderAccessor.getSessionAttributes().get(SESSION).get(USER_SESSION_KEY); 
        if(talker == null) throw new UnAuthenticationException("로그인한 사용자만 채팅에 참여할 수 있습니다.");
        return message;
    }

    @MessageMapping("bye")
    @SendTo("/topic/bye")
    public User bye(String message) {
        User talker = messageHeaderAccessor.getSessionAttributes().get(SESSION).get(USER_SESSION_KEY);
        return talker;
    }
}
```

## 프론트엔드 코드
1. Gradle 로 추가한 라이브러리 스크립트 추가
```html
<script src="/webjars/sockjs-client/sockjs.min.js"></script>
<script src="/webjars/stomp-websocket/stomp.min.js"></script>
```
2. SocketManager 추가
```javascript
export class SocketManager {
    constructor() {
        this.socket = null;
        this.stompClient = null;
    }

    createSocket(socketName) {
        if (this.socket != null) this.disconnect();
        this.socket = new SockJS(socketName);
    }

    connect(callback) {
        this.stompClient = Stomp.over(this.socket);
        this.stompClient.connect({}, callback);
    }

    subscribe(url, callback) {
        this.stompClient.subscribe(url, callback);
    }

    sendMessage(url, contentType, dataObject) {
        if(this.stompClient == null) return;
        this.stompClient.send(url, contentType, JSON.stringify(dataObject));
    }

    disconnect(preFunction, callback) {
        if(preFunction != null) preFunction();
        if (this.stompClient != null) {
            this.stompClient.disconnect();
            this.socket = null;
        }
        if(callback != null) callback();
    }
}
```