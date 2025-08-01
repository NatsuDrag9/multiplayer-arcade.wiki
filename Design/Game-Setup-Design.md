# Game Setup Design

This document details the game setup and session management design for the multiplayer arcade backend, covering session orchestration, player matchmaking, and game lifecycle management.

## Overview

The game setup module orchestrates the entire multiplayer gaming experience, from player matchmaking through game execution and cleanup. It provides a generic framework that supports multiple game types while maintaining server authority and real-time synchronization.

_Central to this architecture is the innovative virtual grid coordinate system that enables seamless cross-platform gaming across devices with vastly different display capabilities._

## Virtual Grid System Design

### Cross-Platform Coordinate Abstraction

**Universal 8-Pixel Base Grid**: All game logic operates in standardized 8-pixel coordinate units, providing a platform-agnostic foundation for multiplayer gaming.

**Multi-Device Scaling Strategy**:

```
Server Virtual Grid (8px base units)
           ↓
    Tile Size Validation
           ↓
Client-Specific Rendering:
• Web Browsers: 24px+ tiles (high resolution)
• Mobile Devices: 16px tiles (medium resolution)
• Embedded Displays: 8px tiles (hardware optimized)
```

**Coordinate Conversion Architecture**:

- **Server-to-Device**: Multiply server coordinates by client's tile_size
- **Device-to-Server**: Divide device coordinates by client's tile_size
- **Validation Framework**: Ensure tile_size is positive integer multiple of 8

### Game Logic Benefits

**Platform Independence**: Games implement logic once in 8-pixel units, automatically supporting all client types
**Network Efficiency**: Server broadcasts minimal coordinate data, clients scale locally
**Consistent Gameplay**: Same game mechanics across web browsers, mobile apps, and embedded devices
**Easy Development**: Game developers work in simple integer coordinates without device concerns

## Session Management Architecture Design

### Session Lifecycle Philosophy

```
┌─────────────────────────────────────────────────────────────┐
│                    Session Lifecycle                       │
│                                                             │
│  Creation → Population → Validation → Activation →         │
│                                                             │
│  ← Cleanup ← Termination ← Execution ← Broadcasting ←     │
└─────────────────────────────────────────────────────────────┘
```

### Core Session Design Principles

- **Server Authority**: All game state managed server-side for security and consistency
- **Type Safety**: Strongly typed session and player data structures
- **Resource Management**: Automatic cleanup and lifecycle management
- **Game Agnostic**: Generic interface supporting multiple game implementations

### Session Structure Design

**Centralized Session Registry**: Global session management with unique identification
**Player Registry Model**: Structured player tracking within sessions
**Game Integration Layer**: Clean separation between session management and game logic
**Activity Tracking**: Session health monitoring and timeout management

## Player Management Design

### Matchmaking Strategy

**Find or Create Pattern**: Automatic player pairing with session reuse optimization
**Sequential Assignment**: Deterministic player ID assignment (1, 2)
**Fair Distribution**: Balanced player assignment across available sessions

### Player Assignment Architecture

**Client State Integration**: Bidirectional binding between clients and sessions
**Notification System**: Real-time updates for session changes
**Session Migration**: Support for session reassignment when needed

### Player Communication Design

**Assignment Notifications**: Clear player role communication
**Opponent Awareness**: Real-time opponent connection status
**State Synchronization**: Initial game state distribution to new players

## Game Lifecycle Management Design

### Activation Strategy

**Condition-Based Starting**: Automatic game start when requirements met
**Command Broadcasting**: System-wide game state change notifications
**Loop Management**: Dedicated update cycle management

### Real-Time Update Architecture

**Tick-Based Processing**: High-frequency game logic updates
**Throttled Broadcasting**: Efficient state synchronization strategy
**Event-Driven Communication**: Immediate notification for critical events

**Update Frequency Design**:

- **Game Logic Tier**: High-frequency processing for responsive gameplay
- **State Broadcast Tier**: Medium-frequency full state synchronization
- **Event Notification Tier**: Immediate delivery for critical game events

### Termination Management

**Graceful Shutdown**: Clean resource deallocation and player notification
**Win Condition Detection**: Automatic game end detection and processing
**Delayed Cleanup**: Session cleanup with grace period for final communications

## Factory Pattern Design Philosophy

### Extensible Game Creation

**Type-Based Factory Selection**: Dynamic game instantiation based on game type
**Event Callback Integration**: Unified event handling across all game types
**Configuration Management**: Per-game-type configuration and setup

### Game Interface Compliance

**Standardized Game Contract**: Common interface for all game implementations
**Lifecycle Management**: Consistent game lifecycle across all game types
**State Management**: Unified state access and manipulation interface

### Event System Architecture

**Callback-Based Events**: Game-to-session event communication
**Message Translation**: Game events converted to network messages
**Broadcast Distribution**: Automatic event distribution to session participants

## Input Processing Design

### Security-First Input Model

**Authorization Validation**: Multi-layer input authorization checking
**Message Type Filtering**: Strict filtering of allowed client message types
**Session Context Validation**: Input processing only within valid game sessions

### Anti-Cheat Architecture

**Server Authority Principle**: All input validation performed server-side
**Rate Limiting Integration**: Built-in abuse prevention mechanisms
**Input Sanitization**: Comprehensive input cleaning and validation

### Processing Pipeline Design

**Parse-Validate-Process Chain**: Structured input processing workflow
**Error Handling**: Graceful handling of invalid or malicious input
**Activity Tracking**: Session activity updates based on valid input

## Event Broadcasting System Design

### Event Distribution Strategy

**Session-Scoped Broadcasting**: Events distributed only to relevant participants
**Message Format Standardization**: Consistent event message structure
**Metadata Integration**: Additional context information for complex events

### Event Categories

**Player Action Events**: Input changes and player interactions
**Game State Events**: Scoring, collisions, and game progression
**System Events**: Session lifecycle and administrative notifications

### Broadcasting Optimization

**Selective Distribution**: Events sent only to interested parties
**Message Prioritization**: Critical events prioritized over routine updates
**Bandwidth Management**: Efficient message payload design

## Resource Management Design

### Session Cleanup Strategy

**Activity-Based Monitoring**: Timeout detection based on session activity
**Automated Cleanup**: Scheduled cleanup processes for inactive sessions
**Resource Deallocation**: Complete resource cleanup including timers and references

### Disconnect Handling Philosophy

**Graceful Degradation**: System continues operating with reduced player count
**Immediate Cleanup**: Quick resource deallocation for disconnected players
**Game State Preservation**: Maintain game integrity during player changes

### Memory Management Design

**Lifecycle Tracking**: Complete session lifecycle monitoring
**Reference Management**: Proper cleanup of circular references and timers
**Garbage Collection Optimization**: Memory usage patterns optimized for GC efficiency

## Performance and Monitoring Design

### Basic Metrics Collection

**Session Statistics**: Count of total, active, and waiting sessions
**Player Distribution**: Total players and session participation rates
**Simple Monitoring**: Basic session and player count tracking through helper functions

### Resource Management

**Inactive Session Cleanup**: 5-minute timeout detection with automatic cleanup
**Disconnect Handling**: Immediate removal of disconnected players from sessions
**Memory Cleanup**: Manual Map cleanup and timer clearing

### Update Timing

**Game Loop Frequency**: 100ms intervals for game logic processing
**Broadcast Throttling**: State broadcasts every 2 seconds to reduce network load
**Immediate Events**: Critical game events sent without delay

## Scalability Considerations

### Current Architecture Limitations

**In-Memory Storage**: All sessions and state stored in JavaScript Maps
**Single Server Design**: Current implementation designed for single server deployment
**Simple Session Management**: Basic session creation and cleanup without persistence

### Resource Management

**Session Isolation**: Individual session failures handled independently
**Basic Cleanup**: Automatic removal of inactive sessions and disconnected players
**Timer Management**: Proper cleanup of game loop timers on session end

## Authoritative Game Interface Design

### Generic Game Contract

**Universal Interface**: All game types implement the same interface for consistent session management, with built-in virtual grid support

**Core Interface Structure**:

```
AuthoritativeGame<TGameState extends BaseGameState>
├── Player Management
│   ├── addPlayer(clientId, playerId)
│   └── removePlayer(clientId)
├── Input Processing (8-pixel coordinates)
│   └── processPlayerInput(clientId, input)
├── Game Lifecycle
│   ├── startGame()
│   ├── tick()
│   └── forceEndGame()
└── State Access (virtual grid coordinates)
    ├── getGameState()
    ├── getGamePhase()
    ├── getPlayerCount()
    ├── isGameActive()
    ├── formatGameStateData() // Returns 8-pixel coordinates
    └── getTargetScore()
```

**Virtual Grid Integration**: Games operate entirely in 8-pixel coordinate space, with coordinate conversion handled transparently by the communication protocol layer

**Cross-Platform State Management**: `formatGameStateData()` returns coordinates in universal 8-pixel units, enabling automatic scaling to any client display resolution

**Type Safety Design**: Generic interface supports different game state types while maintaining consistent coordinate system across all implementations

**Event Integration**: Games emit events with 8-pixel coordinates through callback system for session-level broadcasting

This game setup design provides a robust, scalable foundation for multiplayer game management while maintaining clean separation between game logic and session orchestration, enabling easy extension for new game types and features.
