# Snake Game Design

This document details the design of the Snake game implementation for the multiplayer arcade backend, covering game mechanics, player interactions, and Snake-specific architectural decisions.

## Overview

The Snake game implements a classic two-player competitive Snake game where players control growing snakes on a shared grid, competing to eat food and avoid collisions. The implementation follows the generic `AuthoritativeGame` interface while providing Snake-specific game mechanics.

## Game Mechanics Design

### Core Gameplay Elements

**Grid-Based Movement**: Snake movement occurs on a discrete grid system with 8-pixel coordinate units
**Competitive Multiplayer**: Two players compete simultaneously on the same game board
**Food Collection**: Shared food spawns randomly, eaten by first player to reach it
**Growth System**: Snakes grow in length when consuming food
**Collision Detection**: Players lose when colliding with themselves or opponents

### Win Conditions Design

**Score-Based Victory**: First player to reach target score wins
**Elimination Victory**: Last surviving player wins if opponent collides
**Simultaneous Elimination**: Game ends in draw if both players collide simultaneously

## Player Management Design

### Starting Position Strategy

**Diagonal Positioning**: Players start at opposite corners for maximum separation
**Directional Orientation**: Players face away from each other initially
**Minimal Length**: Players begin with single-segment snakes for quick gameplay

### Player State Model

**Position Tracking**: Current head position and full body segments
**Direction Management**: Current movement direction with input validation
**Growth State**: Current length and scoring information
**Activity Monitoring**: Input timing for anti-cheat rate limiting

## Game Board Design

### Coordinate System Architecture

**8-Pixel Grid Units**: All coordinates use 8-pixel base units for efficient networking
**Wrapping Boundaries**: Players wrap around screen edges instead of wall collision
**40x30 Grid**: Standard board dimensions optimized for multiple screen sizes

### Food System Design

**Random Placement**: Food spawns at random valid grid positions
**Collision Avoidance**: Food cannot spawn inside existing snake bodies
**Single Food Model**: Only one food item exists at a time
**Immediate Replacement**: New food spawns immediately after consumption

## Input Processing Design

### Direction Control System

**Four-Direction Movement**: Up, Down, Left, Right movement commands
**Reverse Prevention**: Players cannot reverse directly into their own body
**Input Validation**: Server validates all direction changes for legitimacy

### Anti-Cheat Measures

**Rate Limiting**: 50ms minimum between input commands per player
**Server Authority**: All input validation occurs server-side
**State Validation**: Input ignored if player dead or game not active

## Movement and Physics Design

### Movement Mechanics

**Discrete Grid Movement**: Snake moves one grid unit per game tick
**Body Following**: Each body segment follows the segment ahead
**Head-First Movement**: Snake head determines movement direction

### Collision Detection Strategy

**Self-Collision**: Check snake head against its own body segments
**Opponent Collision**: Check snake head against opponent's body segments
**Food Collision**: Check snake head against current food position
**Boundary Wrapping**: World edges wrap to opposite side

### Growth Implementation

**Length Increment**: Snake length increases by one segment per food consumed
**Body Extension**: New segments added to tail, not removed until length exceeded
**Score Integration**: Length increases tied to score incrementation

## Event System Design

### Game Event Categories

**Movement Events**: Direction changes with sequence numbers for synchronization
**Scoring Events**: Food consumption with new food position broadcast
**Collision Events**: Player death with collision cause identification
**Game State Events**: Game start, end, and phase transitions

### Event Broadcasting Strategy

**Immediate Events**: Critical events broadcast immediately to all session players
**Sequence Tracking**: Direction changes include sequence numbers for client synchronization
**State Synchronization**: Periodic full state broadcasts supplement event updates

## State Management Design

### Game State Structure

**Player Registry**: Map-based storage of player states by client ID
**Score Tracking**: Separate score tracking by player ID
**Food State**: Current food position coordinates
**Phase Management**: Game phase tracking (waiting, playing, ended)

### State Serialization Design

**Compact Format**: Custom string format for efficient network transmission
**Essential Data Only**: Non-movement data prioritized for state broadcasts
**Coordinate Consistency**: All coordinates in 8-pixel grid units

## Performance Considerations

### Update Frequency Design

**Game Logic Timing**: 100ms tick rate for responsive Snake gameplay
**Collision Efficiency**: O(n) collision detection per snake body
**Memory Management**: Efficient body segment storage and manipulation

### Network Optimization

**State Broadcast Throttling**: Full state updates every 2 seconds
**Event-Driven Updates**: Critical events sent immediately
**Compact Data Format**: Minimal payload sizes for frequent updates

## Game Configuration Design

### Configurable Parameters

**Board Dimensions**: Customizable width and height in grid units
**Target Score**: Adjustable win condition scoring
**Player Limits**: Maximum players per session (currently 2)
**Game Speed**: Configurable base game speed

### Starting Configuration

**Default Board Size**: 40x30 grid optimized for competitive play
**Standard Target Score**: Balanced scoring for reasonable game duration
**Two-Player Focus**: Designed specifically for head-to-head competition

This Snake game design provides competitive multiplayer gameplay while maintaining server authority and efficient network communication suitable for real-time multiplayer gaming.