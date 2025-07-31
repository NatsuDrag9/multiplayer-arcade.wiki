## Web-App Software Architecture

This page describes the software architecture of the client and server with flow diagrams wherever applicable.

### System Overview

The web-app software follows a **modular architecture** with clear separation of concerns between different functional modules. The design emphasizes modularity, reusability, and maintainability.

#### Backend Module

The backend module serves as the **authoritative game server** responsible for managing multiplayer game sessions, client connections, and real-time communication. Built using **Node.js with Express and WebSockets**, it implements a sophisticated client-server architecture that ensures fair gameplay through server-side validation and state management.

The module is organized around **factory patterns and modular design**, with core components including the `AuthoritativeSnakeGame` class that handles server-side game logic, collision detection, and scoring. The `gameSessionManagement` system dynamically creates and manages game sessions, matching players and coordinating gameplay phases. **Multi-protocol communication** is achieved through `messageParser` and `messageRouter` modules that handle both JSON (web/mobile clients) and MessagePack binary serialization (ESP32 embedded devices).

**WebSocket communication** provides real-time bidirectional messaging with comprehensive message routing for game data, player actions, chat, and system commands. The server implements **anti-cheat mechanisms** through input validation, rate limiting, and server-authoritative state management. Session lifecycle management includes automatic cleanup of inactive sessions, graceful disconnection handling, and reconnection support.

The architecture emphasizes **scalability and extensibility** with factory patterns enabling easy addition of new game types, while maintaining **type safety** through TypeScript interfaces and comprehensive message validation. Resource management ensures efficient memory usage and prevents server overload through connection limits and session timeouts.

**Backend Architecture Documentation:**

- [Backend Design Overview](Backend-Design) - High-level architectural patterns and design decisions
- [Backend Implementation Overview](Backend-Implementation) - Implementation patterns and code organization

**Detailed Module Documentation:**

_Server Infrastructure:_

- [Server Design](Server-Design) - Express server, WebSocket setup, and configuration
- [Server Implementation](Server-Implementation) - Server initialization and infrastructure code

_Communication System:_

- [Communication Protocol Design](Communication-Protocol-Design) - Message types, serialization, and protocol design
- [Communication Protocol Implementation](Communication-Protocol-Implementation) - Message parsing, routing, and validation

_Game Management:_

- [Game Setup Design](Game-Setup-Design) - Session management, player matching, and game lifecycle
- [Game Setup Implementation](Game-Setup-Implementation) - Session creation, matchmaking algorithms, and state management

_Individual Games:_

- [Snake Game Design](Snake-Game-Design) - Snake-specific game logic and mechanics design
- [Snake Game Implementation](Snake-Game-Implementation) - Authoritative Snake game implementation

#### Module Interaction Architecture

The system follows a **layered architecture** with clear separation between client platforms, communication protocols, and game logic components.

```mermaid
graph TB
    subgraph "Client Layer"
        WC[Web Clients<br/>JSON Protocol]
        MC[Mobile Clients<br/>JSON Protocol]
        HC[Handheld Console<br/>MessagePack Protocol]
    end

    subgraph "Backend Server"
        subgraph "Server Infrastructure"
            WS[WebSocket Server<br/>Connection Management]
            ES[Express Server<br/>REST API]
        end

        subgraph "Communication Layer"
            CP[Communication Protocol<br/>Multi-format Message Handling]
        end

        subgraph "Game Management"
            GS[Game Setup<br/>Session & Matchmaking]
        end

        subgraph "Game Logic"
            GL[Individual Games<br/>Authoritative Game Logic]
        end
    end

    WC -->|WebSocket| WS
    MC -->|WebSocket| WS
    HC -->|WebSocket| WS

    WS --> CP
    CP --> GS
    GS --> GL

    GL --> GS
    GS --> CP
    CP --> WS
```

#### High-Level System Flow

The following diagram shows the **architectural flow** of how different system components interact:

```mermaid
sequenceDiagram
    participant Clients as Client Layer
    participant Server as Server Infrastructure
    participant Protocol as Communication Protocol
    participant GameMgmt as Game Management
    participant GameLogic as Game Logic

    Clients->>Server: Connection Request
    Server->>Protocol: Route Message
    Protocol->>GameMgmt: Session Assignment
    GameMgmt->>GameLogic: Create Game Instance
    GameLogic->>GameMgmt: Game Ready
    GameMgmt->>Protocol: Session Created
    Protocol->>Server: Response Ready
    Server->>Clients: Connection Established

    Note over Clients,GameLogic: Real-time Gameplay
    Clients->>Server: Player Actions
    Server->>Protocol: Parse & Route
    Protocol->>GameLogic: Process Input
    GameLogic->>Protocol: Game Events
    Protocol->>Server: Broadcast Updates
    Server->>Clients: State Updates
```

#### Cross-Platform Communication Architecture

The system supports **multiple client types** through a **unified communication protocol**:

```mermaid
graph LR
    subgraph "Client Platforms"
        WEB[Web Browser<br/>JavaScript]
        MOBILE[Mobile Apps<br/>React Native]
        EMBEDDED[Handheld Console<br/>ESP32/STM32]
    end

    subgraph "Protocol Layer"
        JSON[JSON Serialization<br/>Human Readable]
        MSGPACK[MessagePack Serialization<br/>Binary Efficient]
    end

    subgraph "Backend Services"
        UNIFIED[Unified Game Server<br/>Protocol Agnostic]
    end

    WEB --> JSON
    MOBILE --> JSON
    EMBEDDED --> MSGPACK

    JSON --> UNIFIED
    MSGPACK --> UNIFIED
```

#### Frontend Module

<!-- To Do: A 200 word summary of frontend module describing its purpose and content  -->

#### Module Interaction Architecture

<!-- To Do: Add a mermaid diagram -->
