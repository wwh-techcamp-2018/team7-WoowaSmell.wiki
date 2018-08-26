# Spring, stomp 라이브러리를 이용해 WebSocket 구현에 대한 기술서입니다.

## 백엔드
**1. Gradle 추가**
```java
compile('org.springframework.boot:spring-boot-starter-websocket')
compile("org.webjars:sockjs-client:1.1.2")
compile("org.webjars:stomp-websocket:2.3.3")
```

**2. ChatRoomName enum 생성**
```java
@Slf4j
@Getter
public enum ChatRoomName {
    GENERAL("/smell-general"),
    CHICKEN("/smell-chicken"),
    PIZZA("/smell-pizza"),
    WESTERN_FOOD("/smell-western-food"),
    KOREAN_FOOD("/smell-korean-food"),
    CHINESE_FOOD("/smell-chinese-food"),
    JAPANESE_FOOD("/smell-japanese-food"),
    SNACK_BAR("/smell-snack-bar"),
    HAMBURGER("/smell-hamburger");

    private String roomName;

    ChatRoomName(String name) {
        this.roomName = name;
    }

    public static boolean isValidChatRoomName(String value) {
        return Arrays.stream(ChatRoomName.values())
                .anyMatch((chatRoomName) -> chatRoomName.name()
                .equals(value));
    }
}
```

**3. WebSocketConfig 파일 생성**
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
        registry.addEndpoint(GENERAL.getRoomName()).addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
        registry.addEndpoint(CHICKEN.getRoomName()).addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
        registry.addEndpoint(PIZZA.getRoomName()).addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
        registry.addEndpoint(WESTERN_FOOD.getRoomName()).addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
        registry.addEndpoint(KOREAN_FOOD.getRoomName()).addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
        registry.addEndpoint(CHINESE_FOOD.getRoomName()).addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
        registry.addEndpoint(JAPANESE_FOOD.getRoomName()).addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
        registry.addEndpoint(SNACK_BAR.getRoomName()).addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
        registry.addEndpoint(HAMBURGER.getRoomName()).addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
    }
}
```

**4. Interceptor 클래스 생성**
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

**5. Message Controller 클래스 생성**
```java
@Slf4j
@Controller
public class ChatController {

    @Autowired
    private ChatMessageService chatMessageService;

    @MessageMapping("info")
    @SendToUser("/queue/info")
    public InitialChatInfoResponseDto info(InitialChatInfoRequestDto initialChatInfoRequestDto,
                                           SimpMessageHeaderAccessor messageHeaderAccessor) {
        User talker = getSessionUser(messageHeaderAccessor.getSessionAttributes());
        return new InitialChatInfoResponseDto(
                chatMessageService.getList(initialChatInfoRequestDto.getRoomId()),
                talker == null ? null : talker.toLimitInfoUser()
        );
    }

    @MessageMapping("chat")
    @SendTo("/topic/message")
    public ChatMessageResponseDto chat(ChatMessageRequestDto chatMessageRequestDto,
                                       SimpMessageHeaderAccessor messageHeaderAccessor) {
        User talker = getSessionUser(messageHeaderAccessor.getSessionAttributes());
        if(talker == null) throw new UnAuthenticationException("로그인한 사용자만 채팅에 참여할 수 있습니다.");

        return chatMessageService.create(
                chatMessageRequestDto,
                talker.toLimitInfoUser()
        );
    }

    @MessageMapping("bye")
    @SendTo("/topic/bye")
    public ChatMessageRequestDto bye(ChatMessageRequestDto message) {
        return message;
    }

    private User getSessionUser(Map<String, Object> sessionAttributes) {
        if(sessionAttributes == null || sessionAttributes.get(SESSION) == null) return null;
        return getUserFromSession((HttpSession) sessionAttributes.get(SESSION));
    }
}
```

## 프론트엔드 코드
**1. Gradle 로 추가한 라이브러리 스크립트 추가**
```html
<script src="/webjars/sockjs-client/sockjs.min.js"></script>
<script src="/webjars/stomp-websocket/stomp.min.js"></script>
```
**2. SocketManager 추가**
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
**3. chat 방과 관련된 CHAT_ROOM 객체 추가**
```javascript
export const CHAT_ROOM = {
    1: {url: "/smell-chicken", name: "치킨"},
    2: {url: "/smell-pizza", name: "피자"},
    3: {url: "/smell-western-food", name: "양식"},
    4: {url: "/smell-korean-food", name: "한식"},
    5: {url: "/smell-chinese-food", name: "중식"},
    6: {url: "/smell-japanese-food", name: "일식"},
    7: {url: "/smell-snack-bar", name: "분식"},
    8: {url: "/smell-hamburger", name: "햄버거"},
    9: {url: "/smell-general", name: "전체"},
};
```
**4. SocketManager 를 이용해 웹소켓 활용 (chat.js 참고)**
```javascript
loadChat() {
    this.socketManager.createSocket(CHAT_ROOM[this.chatRoomId].url);
    this.socketManager.connect(this.onConnect.bind(this));
}

onConnect(frame) {
    this.subscribes();
    $("#chat-message-container").innerHTML = null;
    $("#chat-name").innerText = CHAT_ROOM[this.chatRoomId].name + " 채팅";
    this.socketManager.sendMessage("/info", {}, { roomId: this.chatRoomId });
}

subscribes() {
    this.socketManager.subscribe("/topic/message", this.onReceiveMessage.bind(this));
    this.socketManager.subscribe("/topic/bye", this.onExitOtherUser.bind(this));
    this.socketManager.subscribe("/user/queue/info", this.onReceiveInitialInfo.bind(this));
}
```


***
[웹소켓정리문서](http://hyeooona825.tistory.com/89)