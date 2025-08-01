## Backend Design Overview

This document provides a high-level overview of the multiplayer arcade backend architecture, outlining the key design decisions and architectural patterns that enable real-time multiplayer gaming across different client platforms.

## Key Architectural Innovation: Virtual Grid System

_The defining innovation of this backend architecture is its virtual grid coordinate system that enables seamless cross-platform gaming across devices with vastly different display capabilities._

### Cross-Platform Coordinate Abstraction

The backend operates using a **universal 8-pixel base grid system** that automatically scales to each client's display capabilities:

```
Backend Virtual Grid (8px units) → Client Display Scaling
┌─────────────────────────────────┐
│ Server: All coordinates in      │
│ standardized 8-pixel grid units │
└─────────────────┬───────────────┘
                  │
    ┌─────────────▼─────────────┐
    │    Client Tile Size       │
    │      Validation           │
    └─────────────┬─────────────┘
                  │
┌─────────────────▼─────────────────────────────────┐
│           Multi-Platform Rendering                │
├─────────────┬─────────────┬─────────────────────┤
│ Web Browser │ Mobile App  │ Embedded Display    │
│ (24px tiles)│ (16px tiles)│ (8px tiles)         │
│ 960x720px   │ 640x480px   │ 320x240px           │
└─────────────┴─────────────┴─────────────────────┘
```

### Universal Game Logic Architecture

**Single Authoritative Game State**: The server maintains one game state in 8-pixel grid coordinates, regardless of client diversity:

- **40x30 grid** serves all clients universally
- **Coordinate conversion functions** (`serverToDeviceCoords`, `deviceToServerCoords`) handle display scaling
- **Client-agnostic game logic** - server never needs to know about screen sizes or device capabilities

### Multi-Platform Display Support

**Automatic Scaling Strategy**:

- **Web Clients**: High-resolution displays (24px+ tiles) for detailed graphics
- **Mobile Clients**: Medium-resolution displays (16px tiles) for touch interfaces
- **Embedded Clients**: Low-resolution displays (8px tiles) for hardware constraints
- **Tile Size Validation**: Each client declares its tile_size during connection for coordinate conversion

### Network Efficiency Benefits

**Minimal Bandwidth Usage**:

- Server broadcasts compact grid coordinates (e.g., `food:x:15,y:8`)
- Each client scales coordinates to their display resolution locally
- **Single network protocol** serves all client types efficiently
- **Reduced payload sizes** especially beneficial for embedded devices with limited bandwidth

This virtual grid innovation enables the same multiplayer game session to simultaneously serve a web player on a 4K monitor, a mobile player on a phone, and an embedded player on a custom arcade device - all sharing the same game state seamlessly.

## Architecture Overview

The backend follows a **modular, event-driven architecture** designed for scalability, maintainability, and cross-platform compatibility. The system is organized into distinct modules, each handling specific aspects of the multiplayer gaming experience.

### Core Design Philosophy

- **Server Authority**: All game logic and state management handled server-side
- **Real-time Communication**: WebSocket-based bidirectional messaging
- **Multi-Protocol Support**: JSON for web/mobile, MessagePack for embedded clients
- **Virtual Grid Abstraction**: Universal coordinate system with client-specific scaling
- **Modular Architecture**: Clear separation of concerns across functional modules
- **Type Safety**: Comprehensive TypeScript interfaces and validation
- **Extensibility**: Factory patterns enable easy addition of new features

## System Architecture Components

The backend architecture is organized into three primary modules, each with distinct responsibilities and design patterns:

```mermaid
graph TB
    subgraph "Backend Architecture"
        subgraph "Server Infrastructure"
            WS[WebSocket Server]
            ES[Express Server]
            CM[Connection Management]
        end

        subgraph "Communication Protocol"
            MR[Message Router]
            MP[Message Parser]
            PH[Protocol Handler]
            VG[Virtual Grid System]
        end

        subgraph "Game Management"
            SM[Session Manager]
            MM[Matchmaking]
            GF[Game Factory]
            GL[Game Logic]
        end
    end

    WS --> MR
    ES --> MR
    CM --> MR

    MR --> SM
    MP --> SM
    PH --> SM
    VG --> SM

    SM --> GL
    MM --> GL
    GF --> GL
```

## Module Design Overview

### 1. Server Infrastructure Module

**Design Purpose**: Foundational server setup, connection management, and infrastructure services.

**Key Design Elements**:

- **Express Server Framework**: RESTful API endpoints and middleware configuration
- **WebSocket Server Integration**: Real-time bidirectional communication foundation
- **Connection Lifecycle Management**: Client connection, authentication, and cleanup
- **Security and Middleware**: CORS, Helmet, and request validation
- **Graceful Shutdown Handling**: Clean resource cleanup and connection termination

**Design Patterns**:

- **Singleton Pattern**: Single server instance management
- **Observer Pattern**: Event-driven connection handling
- **Middleware Chain**: Request processing pipeline

_Detailed Documentation: [Server Design](Server-Design) | [Server Implementation](Server-Implementation)_

### 2. Communication Protocol Module

**Design Purpose**: Message processing, protocol abstraction, and cross-platform communication.

**Key Design Elements**:

- **Multi-Protocol Support**: JSON serialization for web/mobile, MessagePack for embedded
- **Message Type System**: Strongly-typed message categories and validation
- **Routing Architecture**: Intelligent message routing to appropriate handlers
- **Client Type Detection**: Automatic protocol selection based on client characteristics
- **Virtual Grid Integration**: Tile size validation and coordinate conversion utilities
- **Error Handling**: Comprehensive message validation and error recovery

**Design Patterns**:

- **Strategy Pattern**: Protocol-specific serialization strategies
- **Command Pattern**: Message routing and handling
- **Factory Pattern**: Message parser instantiation
- **Chain of Responsibility**: Message processing pipeline

_Detailed Documentation: [Communication Protocol Design](Communication-Protocol-Design) | [Communication Protocol Implementation](Communication-Protocol-Implementation)_

### 3. Game Management Module

**Design Purpose**: Session orchestration, game logic coordination, and multiplayer game state management.

**Key Design Elements**:

- **Session Lifecycle Management**: Creation, population, execution, and cleanup
- **Player Matchmaking**: Automatic player pairing and game assignment
- **Authoritative Game Logic**: Server-side game state and rule enforcement
- **Virtual Grid Game State**: All game logic operates in universal 8-pixel coordinates
- **Real-time Synchronization**: State broadcasting and event distribution
- **Resource Management**: Session cleanup and performance optimization

**Design Patterns**:

- **Factory Pattern**: Game session and instance creation
- **State Machine**: Session and game state transitions
- **Observer Pattern**: Event broadcasting to session participants
- **Template Method**: Common game logic interface with specific implementations

_Detailed Documentation: [Game Setup Design](Game-Setup-Design) | [Game Setup Implementation](Game-Setup-Implementation) | [Snake Game Design](Snake-Game-Design) | [Snake Game Implementation](Snake-Game-Implementation)_

## Inter-Module Design Relationships

### Data Flow Architecture

**Incoming Request Flow**:

```
Client Request → Server Infrastructure → Communication Protocol → Virtual Grid Conversion → Game Management
```

**Outgoing Response Flow**:

```
Game Management → Virtual Grid Coordinates → Communication Protocol → Client Scaling → Server Infrastructure → Client Response
```

### Dependency Design

- **Server Infrastructure** provides the foundation for all other modules
- **Communication Protocol** abstracts client differences for game management and handles coordinate conversion
- **Game Management** focuses purely on game logic in universal coordinates without device concerns
- **Virtual Grid System** bridges the gap between diverse client capabilities and unified game logic
- **Loose Coupling** enables independent module development and testing

## Cross-Cutting Design Concerns

### Scalability Design Considerations

**Horizontal Scaling Design**:

- **Stateless Server Design**: Session state isolated and transferable
- **Load Balancer Ready**: Multiple server instances can share client load
- **Database Abstraction**: Game state can be externalized for persistence

**Performance Design**:

- **Efficient Message Processing**: Optimized parsing and routing pipelines
- **Resource Pooling**: Connection and session resource management
- **Garbage Collection Optimization**: Minimal object creation in hot paths

### Error Handling Design

**Graceful Degradation**:

- **Connection Resilience**: Automatic reconnection and state recovery
- **Session Isolation**: Individual session failures don't affect others
- **Resource Cleanup**: Automatic cleanup of failed or abandoned sessions

**Monitoring and Diagnostics**:

- **Health Monitoring**: Real-time server and session health tracking
- **Performance Metrics**: Response times, throughput, and resource usage
- **Error Tracking**: Comprehensive error logging and alerting

## Extensibility Design Framework

### Adding New Games

The architecture supports easy addition of new game types through:

- **Game Interface Contract**: Standard `AuthoritativeGame` interface
- **Virtual Grid Compliance**: New games automatically work across all client types
- **Factory Pattern Extension**: New game factories for session creation
- **Isolated Game Logic**: Game-specific code contained within game modules

### Protocol Extensions

New communication protocols can be added through:

- **Protocol Strategy Pattern**: New serialization strategies
- **Client Type Detection**: Extended client type identification
- **Message Router Extensions**: New message type handling

### Infrastructure Scaling

The system can be extended with:

- **Database Integration**: External state persistence
- **Caching Layers**: Redis or similar for session state
- **Message Queues**: Asynchronous processing for high-load scenarios

This modular design ensures that the backend can evolve and scale while maintaining stability, security, and performance across all supported client platforms, with the virtual grid system serving as the universal foundation that makes true cross-platform multiplayer gaming possible.
