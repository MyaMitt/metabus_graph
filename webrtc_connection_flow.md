# WebRTC Connection Flow in Metaverse

이 문서는 사용자 로그인부터 시작하여 최종적으로 WebRTC 통신(P2P 데이터 채널)을 연결하기까지의 전체 프로세스를 설명합니다.

## 시스템 아키텍처 및 연결 프로세스 다이어그램

```mermaid
sequenceDiagram
    autonumber
    
    actor HostUser as Host User
    participant Host as Host SessionManager
    participant HostWR as Host WebRTCWrapper
    
    participant API as APIManager (HTTPS)
    participant WS as Signaling Server (WSS)
    
    participant GuestWR as Guest WebRTCWrapper
    participant Guest as Guest SessionManager
    actor GuestUser as Guest User
    
    HostUser->>Host: 로그인 시도 (HTTPS)
    GuestUser->>Guest: 로그인 시도 (HTTPS)
    
    Note over Host, API: 1. Session Join (HTTPS)
    Host->>API: RequestSessionJoin() [POST]
    Guest->>API: RequestSessionJoin() [POST]
    API-->>Host: OnJoinResponseReceived
    API-->>Guest: OnJoinResponseReceived
    
    Note over Host, WS: 2. WebSocket Signaling Connect
    Host->>WS: ConnectToSignalingServer()
    Guest->>WS: ConnectToSignalingServer()
    
    Note over WS: [서버] JoinRoom Logic (Redis & DB)<br>방 접속자 수(count) 조회 및 Host 권한 할당
    WS-->>Host: OnWebSocketConnected() & OnWebSocketMessage(role=Host)
    WS-->>Guest: OnWebSocketConnected() & OnWebSocketMessage(role=Guest)
    
    Note over Host, Guest: 3. Role에 따른 맵 로드 및 초기화 분기
    
    Host->>Host: EnterTargetLevel() (Host 먼저 맵 로드 시작)
    Host->>Host: OnMapLoadCompleted()
    Host->>HostWR: StartWebRTCConnection()
    
    Note over Guest: Guest는 Host의 Offer를 수신할 수 있도록 대기
    Guest->>GuestWR: StartWebRTCConnection() (WebRTC 대기 상태)
    
    Note over HostWR, GuestWR: 4. WebRTC Negotiation (Parallel)
    
    par ICE Candidate Gathering (양방향)
        HostWR-->>Host: OnSignalingGenerated(candidate)
        Host->>WS: SendSignalingMessage("candidate")
        Note over WS: [서버] Redis Pub/Sub Relay (targetSocketId 기반)
        WS-->>Guest: OnWebSocketMessage("candidate")
        Guest->>GuestWR: ReceiveRemoteCandidate()
        
        GuestWR-->>Guest: OnSignalingGenerated(candidate)
        Guest->>WS: SendSignalingMessage("candidate")
        WS-->>Host: OnWebSocketMessage("candidate")
        Host->>HostWR: ReceiveRemoteCandidate()
    and SDP Offer / Answer Exchange (Host -> Guest)
        Note over HostWR: CreateOffer()
        HostWR-->>Host: OnSignalingGenerated(offer)
        Host->>WS: SendSignalingMessage("offer")
        Note over WS: [서버] Redis Pub/Sub Relay (targetSocketId 기반)
        
        WS-->>Guest: OnWebSocketMessage("offer")
        Guest->>GuestWR: ReceiveRemoteSdp("offer")
        
        Note over GuestWR: (내부 엔진) CreateAnswer 자동 수행
        GuestWR-->>Guest: OnSignalingGenerated(answer)
        Guest->>WS: SendSignalingMessage("answer")
        
        WS-->>Host: OnWebSocketMessage("answer")
        Host->>HostWR: ReceiveRemoteSdp("answer")
    end
    
    Note over HostWR, GuestWR: 5. P2P Connection Established
    HostWR-->>Host: OnDataChannelStateChanged(bIsOpen=true)
    GuestWR-->>Guest: OnDataChannelStateChanged(bIsOpen=true)
    
    Note over Guest: 6. Guest 맵 진입 (Host 연결 성공 보장 후)
    Guest->>Guest: EnterTargetLevel() (Guest 맵 로드 시작)
    
    HostWR-->>Host: OnP2PDataReceived(Message)
    GuestWR-->>Guest: OnP2PDataReceived(Message)
```

<br>

## 상세 프로세스 (함수명, Input/Output, 성공/실패 조건)

### 1. 로그인 및 세션 정보 요청 (HTTPS)
*   **Trigger**: 유저가 로그인 성공 시 (또는 AuthManager에서 인증 완료 시)
*   **함수명**: `UMetaverseAuthManager::OnAuthCompleted` ➡️ `UMetaverseSessionManager::RequestSessionJoin()`
*   **Input**: `AccessToken` (AuthManager에서 획득)
*   **동작**: API 서버에 세션 참여를 위한 HTTP POST 요청을 보냅니다.
*   **Output**: HTTP Response (`OnJoinResponseReceived` 콜백 실행)
*   **성공 시 조건**: HTTP Status 200, 세션/유저 정보 수신 완료 ➡️ `ConnectToSignalingServer()` 호출
*   **실패 시 조건**: HTTP Status Error, 통신 타임아웃 ➡️ 연결 실패 로그 출력 후 종료 또는 재시도

### 2. 시그널링 웹소켓 연결 (WebSocket)
*   **함수명**: `UMetaverseSessionManager::ConnectToSignalingServer()`
*   **Input**: 서버 WebSocket 주소 (Relay 주소)
*   **동작**: IWebSocket 모듈을 사용해 비동기 연결 시도
*   **성공 시 조건**: 웹소켓 연결 수립 ➡️ `OnWebSocketConnected()` 호출
*   **실패 시 조건**: 연결 거부 ➡️ `OnWebSocketConnectionError()` 호출 후 `HandleRetryConnection()` 으로 재연결(최대 5회) 시도

### 3. 역할 및 고유 소켓 ID 할당 (서버 & 클라이언트 로직)
*   **서버 로직 (`signaling_service.js: joinRoom`)**:
    *   **로직**: 클라이언트가 웹소켓으로 접속하면, Redis의 카운터(`room:count:{roomId}`)를 조회합니다.
    *   **Host 동적 할당**: 방에 제일 처음 들어온 사람(count === 1)이면 기존 찌꺼기 키를 무시하고 무조건 `HOST`를 부여합니다. 이후 들어오는 사람은 `GUEST`가 됩니다. DB(`UserSession`)에도 이 상태를 업데이트합니다.
    *   **Output 전송**: 할당된 Role과 고유 Socket ID를 포함하여 `my_session_info` JSON을 클라이언트로 반환합니다. 
    *   **Late Join 우회**: GUEST가 먼저 들어와 있고 HOST가 늦게 들어온 경우, 서버가 기존 GUEST들을 대신하여 가짜 `request_offer`를 HOST에게 보내어 WebRTC 플로우를 촉발시킵니다.
*   **클라이언트 함수명**: `UMetaverseSessionManager::OnWebSocketMessage(Message)`
*   **Input**: `Message` JSON String (`{"type": "my_session_info", "role": "...", "socketId": "..."}`)
*   **동작**: 서버가 정해준 논리적 역할(`role`)을 저장.
    *   **Host인 경우**: 바로 `EnterTargetLevel()`을 호출하여 해당 Step에 매핑된 레벨 로드를 시작합니다.
    *   **Guest인 경우**: 바로 이동하지 않고 WebRTC 연결을 맺기 위해 Host의 Offer를 대기합니다.

### 4. 맵 로드 및 WebRTC 초기화
*   **함수명**: `UMetaverseSessionManager::OnMapLoadCompleted(UWorld* World)` ➡️ `InitializeWebRTCAfterLevelLoad()`
*   **동작**: 언리얼 레벨이 전부 로드되면 비로소 WebRTC 엔진을 초기화합니다.
*   **Output**: `UWebRTCWrapper::StartWebRTCConnection()` 호출하여 로컬 PeerConnection 및 미디어/데이터 채널 객체를 준비합니다.

### 5. WebRTC 시그널링 및 P2P 연결 맺기 (SDP / ICE 교환 병렬 처리)
이 과정은 네트워크 딜레이에 따라 비동기적이고 병렬적으로 진행됩니다.

#### [병렬 작업 A] SDP Offer / Answer 교환
*   **Host 역할**:
    *   **함수**: `UWebRTCWrapper::CreateOffer(PeerId)`
    *   **Output**: WebRTC 엔진이 `OnSignalingGenerated` 델리게이트 발동 ➡️ `SendSignalingMessage(offer)`
*   **Guest 역할**:
    *   **수신**: `OnWebSocketMessage`에서 `offer` 타입 감지
    *   **함수**: `UWebRTCWrapper::ReceiveRemoteSdp("offer")`
    *   **Output (자동)**: WebRTC 엔진 내에서 Answer 생성 후 `OnSignalingGenerated` 발동 ➡️ `SendSignalingMessage(answer)`
*   **Host 수신**:
    *   **수신**: `OnWebSocketMessage`에서 `answer` 타입 감지
    *   **함수**: `UWebRTCWrapper::ReceiveRemoteSdp("answer")` ➡️ P2P 정보 합의 완료

#### [병렬 작업 B] ICE Candidate 교환
*   **발견 시**: WebRTC 내부 엔진이 STUN 서버 등을 통해 후보(Candidate)를 찾으면 `OnSignalingGenerated` 발송 ➡️ 서버에 `candidate` 타입으로 전송
*   **수신 시**: 상대방의 Candidate를 웹소켓으로 받으면 `UWebRTCWrapper::ReceiveRemoteCandidate(...)` 호출하여 로컬에 추가. (이 과정은 서로의 Candidate를 다 찾고 성공할 때까지 계속 병렬로 반복됩니다.)

### 6. 연결 완료 및 실제 통신
*   **함수명**: `UMetaverseSessionManager::OnDataChannelStateChanged(PeerId, bIsOpen)`
*   **Input**: `PeerId` (상대방 SocketId), `bIsOpen` (연결 성공 여부 boolean)
*   **성공 시 조건 (`bIsOpen == true`)**: 
    *   P2P 데이터 통신 채널이 열립니다. 
    *   **Guest의 경우**: 이 시점에 Host와 연결이 완료되었음을 보장받고, Host와 동일한 레벨로 진입하기 위해 비로소 `EnterTargetLevel()`을 호출합니다.
*   **P2P 데이터 수신**: `UMetaverseSessionManager::OnP2PDataReceived(PeerId, Message)`를 통해 상대방 아바타 위치나 평가지(Assessment) 데이터 등 실시간 패킷을 처리합니다.
*   **실패 시 조건 (`bIsOpen == false`)**: 중간에 네트워크가 끊어지거나 ICE 연결을 찾지 못한 경우 호출됩니다. 재접속 로직이 필요합니다.
