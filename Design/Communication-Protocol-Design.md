# Communication Protocol Design

This document details the communication protocol architecture for the multiplayer arcade backend, covering message processing, protocol abstraction, and cross-platform communication strategies.

## Overview

The communication protocol module handles all message processing between clients and the server, providing protocol abstraction and cross-platform compatibility. It supports multiple serialization formats and implements comprehensive message validation and routing.

## Protocol Architecture Design

### Multi-Protocol Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Types                             │
├─────────────────┬─────────────────┬─────────────────────────┤
│   Web Clients   │ Mobile Clients  │   Embedded Clients      │
│     (JSON)      │     (JSON)      │    (MessagePack)        │
└─────────┬───────┴─────────┬───────┴─────────┬───────────────┘
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
    ┌─────────────────────▼─────────────────────┐
    │          Protocol Handler                 │
    │   ┌─────────────┐   ┌─────────────────┐   │
    │   │    JSON     │   │   MessagePack   │   │
    │   │ Serializer  │   │   Serializer    │   │
    │   └─────────────┘   └─────────────────┘   │
    └─────────────────────┬─────────────────────┘
                          │
    ┌─────────────────────▼─────────────────────┐
    │            Message Router                 │
    └───────────────────────────────────────────┘
```

### Protocol Selection Philosophy

**Automatic Detection Approach**: Client type determines protocol automatically

- **JSON Protocol**: Human-readable format for web/mobile debugging
- **MessagePack Protocol**: Binary efficiency for embedded device bandwidth optimization
- **Transparent Handling**: Protocol differences abstracted from application logic

## Message Type System Design

### Message Hierarchy Architecture

**Strongly-Typed Message Categories**: Each message type serves specific communication purposes

**Core Message Classifications**:

- **Connection Messages**: Client identification and handshaking
- **Command Messages**: System commands and lifecycle control
- **Game Data Messages**: Player actions and state synchronization
- **Status Messages**: System notifications and player assignments
- **Chat Messages**: Optional player communication feature

### Message Structure Philosophy

**Consistent Base Structure**: All messages share common identification and timing fields
**Type-Specific Extensions**: Each message category adds relevant fields
**Validation Framework**: Comprehensive structure and content validation

## Message Processing Architecture Design

### Parser Design Strategy

**Protocol-Agnostic Processing**: Unified parsing interface regardless of serialization format
**Multi-Stage Validation**: Structure, type, and content validation layers
**Error Recovery**: Graceful handling of malformed or invalid messages

### Router Design Pattern

**Command Pattern Implementation**: Message routing through handler dispatch
**Chain of Responsibility**: Sequential message processing pipeline
**Result Tracking**: Comprehensive routing outcome reporting

### Handler Interface Design

**Callback-Based Architecture**: Flexible handler registration system
**Type Safety**: Strongly-typed handler signatures
**Error Propagation**: Structured error handling and reporting

## Security and Validation Design

### Input Security Strategy

**Multi-Layer Defense**: Protocol, type, and content validation layers
**Authorization Model**: Session-based message authorization
**Anti-Cheat Framework**: Server-side input validation and rate limiting

### Message Authorization Design

**Client Type Restrictions**: Different privileges for different client types
**Session Validation**: Message authorization based on session membership
**Input Sanitization**: Comprehensive input cleaning and validation

## Specialized Protocol Features Design

### Tile Size Validation System

**Embedded Device Configuration**: Display parameter validation for hardware clients
**Coordinate Conversion Framework**: Server-to-device coordinate transformation
**Validation Response System**: Accept/reject notification with detailed feedback

### Chat System Architecture

**Broadcast Strategy Design**: Multi-tier message distribution

- **Session Broadcasting**: Priority delivery to game session members
- **Global Broadcasting**: System-wide message distribution
- **Auto-Reply System**: Single-client testing support

## Protocol Performance Design

### Serialization Strategy

**Format Selection Based on Client Type**:

- **MessagePack for ESP32**: Binary format reduces message size for embedded devices
- **JSON for Web/Mobile**: Text format enables easy debugging in browser developer tools

### Message Frequency Design

**Update Timing Strategy**:

- **Game Logic Updates**: 100ms intervals for responsive gameplay
- **State Broadcasting**: Every 2 seconds (throttled) to reduce network traffic
- **Event Broadcasting**: Immediate delivery for critical game events

### Data Format Optimization

**Compact State Representation**: Custom string format for efficient game state transmission
**Minimal Payloads**: Only essential data included in regular updates

## Error Handling Design

### Connection Error Management

**WebSocket State Checking**: Verify connection status before sending messages
**Basic Error Logging**: Console output for parsing and routing failures
**Message Validation**: Multiple validation layers to reject malformed messages

### Parsing Error Recovery

**Try-Catch Protection**: JSON parsing wrapped in error handling
**Graceful Failure**: Invalid messages logged and ignored without crashing
**Type Validation**: Message structure verification before processing

### Error Reporting

**Simple Error Responses**: Basic error indication through routing results
**Console Diagnostics**: Error logging for debugging and monitoring
**Message Rejection**: Silent rejection of invalid or unauthorized messages

### Extensibility Framework

**Message Type Addition**: New message types can be added through router updates
**Client Type Expansion**: New client types supported through detection function updates
**Handler Registration**: New message handlers integrated through callback system
