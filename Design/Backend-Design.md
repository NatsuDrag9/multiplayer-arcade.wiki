## Backend Design Overview

This document provides a high-level overview of the multiplayer arcade backend architecture, outlining the key design decisions and architectural patterns that enable real-time multiplayer gaming across different client platforms.

## Architecture Overview

The backend follows a **modular, event-driven architecture** designed for scalability, maintainability, and cross-platform compatibility. The system is organized into distinct modules, each handling specific aspects of the multiplayer gaming experience.

### Core Design Philosophy

- **Server Authority**: All game logic and state management handled server-side
- **Real-time Communication**: WebSocket-based bidirectional messaging
- **Multi-Protocol Support**: JSON for web/mobile, MessagePack for embedded clients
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
Client Request → Server Infrastructure → Communication Protocol → Game Management
```

**Outgoing Response Flow**:

```
Game Management → Communication Protocol → Server Infrastructure → Client Response
```

### Dependency Design

- **Server Infrastructure** provides the foundation for all other modules
- **Communication Protocol** abstracts client differences for game management
- **Game Management** focuses purely on game logic without communication concerns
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

This modular design ensures that the backend can evolve and scale while maintaining stability, security, and performance across all supported client platforms.## Backend Design Overview

This document provides a high-level overview of the multiplayer arcade backend architecture, outlining the key design decisions and architectural patterns that enable real-time multiplayer gaming across different client platforms.

## Architecture Overview

The backend follows a **modular, event-driven architecture** designed for scalability, maintainability, and cross-platform compatibility. The system is organized into distinct modules, each handling specific aspects of the multiplayer gaming experience.

### Core Design Philosophy

- **Server Authority**: All game logic and state management handled server-side
- **Real-time Communication**: WebSocket-based bidirectional messaging
- **Multi-Protocol Support**: JSON for web/mobile, MessagePack for embedded clients
- **Modular Architecture**: Clear separation of concerns across functional modules
- **Type Safety**: Comprehensive TypeScript interfaces and validation
- **Extensibility**: Factory patterns enable easy addition of new features

## System Architecture Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Layer                             │
│  Web Clients (JSON) | Mobile (JSON) | Handheld (MessagePack)│
└─────────────────────┬───────────────────────────────────────┘
                     │
┌─────────────────────▼───────────────────────────────────────┐
│                Server## Backend Design

This document outlines the architectural design of the multiplayer arcade backend server, detailing the patterns, structures, and design decisions that enable real-time multiplayer gaming across different client platforms.

## Architecture Overview

The backend follows a **modular, event-driven architecture** built on Node.js with WebSockets for real-time communication. The design emphasizes server authority, type safety, and cross-platform compatibility while maintaining scalability and extensibility.

### Core Design Principles

- **Server Authority**: All game logic and state management handled server-side
- **Real-time Communication**: WebSocket-based bidirectional messaging
- **Multi-Protocol Support**: JSON for web/mobile, MessagePack for embedded clients
- **Type Safety**: Comprehensive TypeScript interfaces and validation
- **Modular Architecture**: Clear separation of concerns across functional modules
- **Extensibility**: Factory patterns enable easy addition of new game types

## System Architecture

### High-Level Component Design

```

┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ Web Clients │ │ Mobile Clients │ │ Handheld Console│
│ (JSON) │ │ (JSON) │ │ (MessagePack) │
└─────────┬───────┘ └─────────┬───────┘ └─────────┬───────┘
│ │ │
└──────────────────────┼──────────────────────┘
│
┌─────────────▼──────────────┐
│ WebSocket Server │
│ (Message Routing) │
└─────────────┬──────────────┘
│
┌─────────────▼──────────────┐
│ Game Session Manager │
│ (Session Lifecycle) │
└─────────────┬──────────────┘
│
┌─────────────▼──────────────┐
│ Authoritative Games │
│ (Game Logic & State) │
└────────────────────────────┘

````

### Module Interaction Design

**WebSocket Layer** → **Message Processing** → **Session Management** → **Game Logic** → **State Broadcasting**

## Core Module Design

### 1. WebSocket Server (`websocket.ts`)

**Design Purpose**: Central connection hub managing all client WebSocket connections.

**Key Design Patterns**:
- **Observer Pattern**: Event-driven connection handling
- **Factory Pattern**: Dynamic client type determination
- **Resource Management**: Connection lifecycle and cleanup

**Design Characteristics**:
```typescript
// Client type determination based on User-Agent and URL parameters
const clientType = determineClientType(userAgent, url);

// Per-client connection state management
const client: Client = {
  id: clientId,
  ws,
  type: clientType,
  validated: false,
};
````

**Connection Flow Design**:

1. **Connection Establishment**: Client connects via WebSocket
2. **Type Detection**: Determine client type (web/mobile/esp32)
3. **Validation**: Tile size validation for embedded clients
4. **Session Assignment**: Assign to game session
5. **Message Routing**: Route messages to appropriate handlers

### 2. Message Processing Architecture

#### Message Router (`messageRouter.ts`)

**Design Philosophy**: Type-safe message routing with comprehensive validation.

**Routing Strategy**:

```typescript
interface RoutingResult {
  success: boolean;
  messageType: string;
  handlerCalled: string | null;
  error?: string;
}
```

**Message Flow Design**:

- **Reception**: Parse and validate incoming messages
- **Type Checking**: Ensure message structure integrity
- **Handler Routing**: Route to appropriate specialized handlers
- **Error Handling**: Graceful failure with detailed logging

#### Message Parser (`messageParser.ts`)

**Design Approach**: Multi-protocol parsing with client-specific serialization.

**Protocol Handling**:

```typescript
// ESP32 clients use MessagePack binary protocol
if (clientType === "esp32") {
  parsedMessage = decode(data);
}
// Web/mobile clients use JSON text protocol
else {
  parsedMessage = JSON.parse(data);
}
```

**Validation Strategy**:

- **Structure Validation**: Ensure required fields present
- **Type Guards**: TypeScript type safety enforcement
- **Content Validation**: Validate message content semantics

### 3. Game Session Management (`gameSessionManagement.ts`)

**Design Architecture**: Session lifecycle and player matchmaking system.

**Session Design Pattern**:

```typescript
interface GameSession {
  id: string;
  players: Map<number, Client>;
  game: AuthoritativeGame;
  lastUpdate: number;
  gameLoop?: NodeJS.Timeout;
  stateBroadcastCounter: number;
}
```

**Key Design Components**:

**Player Assignment Strategy**:

- **Session Discovery**: Find available sessions needing players
- **Dynamic Creation**: Create new sessions when needed
- **Player ID Assignment**: Assign sequential player IDs (1, 2)
- **Game Integration**: Add players to authoritative game logic

**Session Lifecycle Management**:

- **Creation**: Factory-based session instantiation
- **Population**: Player matching and assignment
- **Activation**: Game start when requirements met
- **Termination**: Cleanup on completion or disconnection

**Game Loop Design**:

```typescript
// 100ms tick rate for smooth gameplay
session.gameLoop = setInterval(() => {
  updateGameSession(session);
}, 100);
```

### 4. Authoritative Game Architecture

#### Game Interface Design (`AuthoritativeGame.ts`)

**Design Philosophy**: Generic interface supporting multiple game types.

**Interface Contract**:

```typescript
interface AuthoritativeGame<TGameState extends BaseGameState> {
  // Player lifecycle
  addPlayer(
    clientId: string,
    playerId: number
  ): { success: boolean; playerId?: number };
  removePlayer(clientId: string): void;

  // Input processing
  processPlayerInput(clientId: string, input: unknown): boolean;

  // Game lifecycle
  startGame(): void;
  tick(): void;
  forceEndGame(): void;

  // State access
  getGameState(): TGameState;
  getGamePhase(): TGameState["gamePhase"];
  formatGameStateData(): string;
}
```

#### Snake Game Implementation (`AuthoritativeSnakeGame.ts`)

**Game Logic Design**:

- **Server Authority**: All movement, collision, and scoring on server
- **Player State Management**: Dual-player state tracking
- **Event System**: Callback-based event emission for client updates
- **Coordinate System**: 8-pixel grid units for efficient network transmission

**Key Design Features**:

**Movement System**:

```typescript
// Grid-based movement with wrapping
private movePlayer(player: PlayerSnakeState): void {
  // Calculate new position based on direction
  // Handle world wrapping
  // Update body segments
}
```

**Anti-Cheat Design**:

- **Input Rate Limiting**: Prevent input spam
- **Direction Validation**: Prevent invalid moves (reversing)
- **Server State Authority**: Client cannot manipulate game state

**Event Broadcasting**:

```typescript
// Type-safe event emission to session
this.emitEvent("food_eaten", {
  playerId: player.playerId,
  newFoodX: this.gameState.food.x,
  newFoodY: this.gameState.food.y,
});
```

### 5. Factory Pattern Design (`gameSessionFactories.ts`)

**Design Purpose**: Extensible game session creation with event handling.

**Factory Architecture**:

```typescript
export function createSnakeGameSession(): SnakeGameSession {
  // Event handler for game events
  const handleGameEvent = (event: string, data: Record<string, unknown>) => {
    // Convert to network message and broadcast
  };

  // Create authoritative game with event callback
  const snakeGame = new AuthoritativeSnakeGame(config, handleGameEvent);

  return completeSession;
}
```

**Extensibility Design**:

- **Game Type Enum**: Supports future game additions
- **Factory Selector**: Dynamic game creation based on type
- **Event Standardization**: Consistent event handling across games

## Communication Protocol Design

### Message Type Architecture

**Core Message Categories**:

- **Connection Messages**: Client identification and handshaking
- **Game Data Messages**: Player actions and game state updates
- **Command Messages**: System commands and game lifecycle
- **Status Messages**: System status and player assignments
- **Chat Messages**: Player communication (optional feature)

### Protocol Serialization Strategy

**Client-Specific Protocols**:

```typescript
// Efficient binary for embedded devices
if (clientType === "esp32") {
  const buffer = encode(message); // MessagePack
  ws.send(buffer);
}
// Human-readable for web debugging
else {
  const jsonString = JSON.stringify(message); // JSON
  ws.send(jsonString);
}
```

**Design Benefits**:

- **Performance**: Binary protocol reduces bandwidth for embedded
- **Debugging**: JSON protocol enables easy web debugging
- **Compatibility**: Transparent protocol handling

## State Synchronization Design

### Server Authority Model

**Authority Distribution**:

- **Game Logic**: 100% server authoritative
- **Input Processing**: Client sends, server validates
- **State Broadcasting**: Server pushes authoritative state
- **Event Notification**: Server broadcasts game events

### Update Frequency Strategy

**Tick Rates**:

- **Game Logic**: 100ms (10 FPS) for responsive gameplay
- **State Broadcasting**: Every 2 seconds for efficiency
- **Event Broadcasting**: Immediate for important events

**Design Rationale**:

- **Responsiveness**: Fast enough for real-time gameplay
- **Efficiency**: Minimizes network traffic
- **Reliability**: Server authority prevents client-side cheating

## Scalability and Performance Design

### Resource Management

**Connection Limits**: Configurable per-session player limits
**Session Cleanup**: Automatic cleanup of inactive sessions
**Memory Management**: Efficient object pooling and cleanup

### Session Isolation

**Design Benefits**:

- **Fault Tolerance**: Session failures don't affect others
- **Resource Isolation**: Each session has dedicated resources
- **Scalability**: Easy horizontal scaling of sessions

## Security Design

### Input Validation

**Multi-Layer Validation**:

- **Message Structure**: TypeScript interface validation
- **Content Validation**: Game-specific input validation
- **Rate Limiting**: Prevent input flooding
- **Anti-Cheat**: Server-side validation of all actions

### Connection Security

**Client Authentication**: UUID-based unique client identification
**Session Integrity**: Session-based player validation
**Type Safety**: Comprehensive TypeScript type checking

This design architecture provides a robust foundation for real-time multiplayer gaming while maintaining extensibility for future enhancements and additional game types.
