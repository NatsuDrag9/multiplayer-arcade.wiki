# Game Setup Implementation

This document details the actual implementation of the game setup and session management for the multiplayer arcade backend, covering the specific code for session orchestration, player matchmaking, and game lifecycle management.

## Session Storage Implementation (`gameSessionManagement.ts`)

### Global Session Registry

```typescript
export const gameSessions: Map<string, GameSession> = new Map();
```

## Session Discovery and Creation Implementation

### Find or Create Function

```typescript
export function findOrCreateGameSession(): GameSession {
  // Try to find a session that needs players
  const availableSession = Array.from(gameSessions.values()).find(
    (session) =>
      session.players.size < 2 && session.game.getGamePhase() === 'waiting'
  );

  if (availableSession) {
    return availableSession;
  }

  // Create new session - using factory function
  const newSession = createSnakeGameSession();
  gameSessions.set(newSession.id, newSession);
  console.log(`Created new game session: ${newSession.id}`);
  return newSession;
}
```

## Player Assignment Implementation

### Player Assignment Function

```typescript
export function assignPlayerToSession(client: Client): void {
  const session = findOrCreateGameSession();

  // Assign player ID (1 or 2)
  let playerId: number;
  if (!session.players.has(1)) {
    playerId = 1;
  } else if (!session.players.has(2)) {
    playerId = 2;
  } else {
    // Session is full, create new one
    const newSession = findOrCreateGameSession();
    playerId = 1;
    // Update session reference
    session.id = newSession.id;
    session.players = newSession.players;
    session.game = newSession.game;
    session.lastUpdate = newSession.lastUpdate;
  }

  console.log('Session: ', session);

  // Update client info
  client.playerId = playerId;
  client.gameSessionId = session.id;

  // Add to session
  session.players.set(playerId, client);

  // Add player to AuthoritativeGame
  const result = session.game.addPlayer(client.id, playerId);
  if (!result.success) {
    console.error(`Failed to add player ${client.id} to game`);
    return;
  }
  console.log(`Player ${client.id} added to game with ID ${result.playerId}`);

  console.log(`Player ${playerId} joined session ${session.id} (${session.players.size}/2 players)`);

  // Send player assignment message
  const assignmentMessage: StatusMessage = {
    type: 'status',
    status: 'player_assignment',
    message: `You are Player ${playerId}`,
    data: {
      playerId: playerId,
      sessionId: session.id,
      playerCount: session.players.size,
    },
    timestamp: Date.now(),
  };

  sendMessage(client.ws, assignmentMessage, client.type);

  // Notify existing players about new player
  session.players.forEach((player, pid) => {
    if (pid !== playerId) {
      const newPlayerMessage: StatusMessage = {
        type: 'status',
        status: 'opponent_connected',
        message: `Player ${playerId} joined the game`,
        data: {
          playerId: playerId,
          sessionId: session.id,
          playerCount: session.players.size,
        },
        timestamp: Date.now(),
      };
      sendMessage(player.ws, newPlayerMessage, player.type);
    }
  });

  // Send current game state to the new player
  sendGameStateToPlayer(client, session);

  // Check if game can start
  if (session.players.size === 2) {
    startGameSession(session);
  }
}
```

## Game State Synchronization Implementation

### Send Game State to Player

```typescript
export function sendGameStateToPlayer(client: Client, session: GameSession): void {
  // Send initial game state and target score to be achieved
  const gameStateData = session.game.formatGameStateData();
  const targetScore = session.game.getTargetScore();

  const gameStateMessage: GameDataMessage = {
    type: 'game_data_message',
    data_type: 'game_state',
    data: `${gameStateData};target_score: ${targetScore}`,
    player_id: client.playerId?.toString(),
    clientId: client.id,
    sessionId: session.id,
    timestamp: Date.now(),
  };

  console.log('Sending game state to player: ', client.playerId);

  sendMessage(client.ws, gameStateMessage, client.type);
}
```

### Broadcast Game State to Session

```typescript
export function broadcastGameStateToSession(session: GameSession): void {
  const gameStateData = session.game.formatGameStateData();

  const gameStateMessage: GameDataMessage = {
    type: 'game_data_message',
    data_type: 'game_state',
    data: gameStateData,
    sessionId: session.id,
    timestamp: Date.now(),
  };

  for (const [, client] of session.players) {
    sendMessage(client.ws, gameStateMessage, client.type);
  }
}
```

## Game Lifecycle Implementation

### Game Start Function

```typescript
export function startGameSession(session: GameSession): void {
  // Use game's startGame method instead of manually setting phase
  session.game.startGame();
  session.lastUpdate = Date.now();
  session.stateBroadcastCounter = 0;

  // Send game_start command message
  const gameStartMessage: CommandMessage = {
    type: 'command',
    command: 'game_start',
    sessionId: session.id,
    timestamp: Date.now(),
  };

  session.players.forEach((player) => {
    sendMessage(player.ws, gameStartMessage, player.type);
  });

  console.log(`Game started in session ${session.id}`);

  // Start game update loop
  startGameLoop(session);
}
```

### Game Loop Implementation

```typescript
function startGameLoop(session: GameSession): void {
  if (session.gameLoop) {
    clearInterval(session.gameLoop);
  }

  session.gameLoop = setInterval(() => {
    updateGameSession(session);
  }, 100); // Update every 100ms
}
```

### Game Update Function

```typescript
function updateGameSession(session: GameSession): void {
  if (session.game.getGamePhase() !== 'playing') {
    console.log('Game phase in updateGameSession(): ', session.game.getGamePhase());
    return;
  }

  // Let the authoritative game handle the update
  session.game.tick();
  session.lastUpdate = Date.now();

  // Increment the counter
  session.stateBroadcastCounter++;

  // Broadcast updated state every 20 ticks (20 * 100ms = 2 sec)
  if (session.stateBroadcastCounter >= 20) {
    broadcastGameStateToSession(session);
    session.stateBroadcastCounter = 0;
  }

  // Check if game ended
  if (session.game.getGamePhase() === 'ended') {
    endGameSession(session);
  }
}
```

### Game End Implementation

```typescript
export function endGameSession(session: GameSession, winner?: number): void {
  // Force end the game if not already ended
  if (session.game.getGamePhase() !== 'ended') {
    session.game.forceEndGame();
  }

  if (session.gameLoop) {
    clearInterval(session.gameLoop);
    session.gameLoop = undefined;
  }

  // Send game_end command message
  const gameEndMessage: CommandMessage = {
    type: 'command',
    command: 'game_end',
    data: winner ? `Player ${winner} wins!` : 'Game ended',
    sessionId: session.id,
    timestamp: Date.now(),
  };

  session.players.forEach((player) => {
    sendMessage(player.ws, gameEndMessage, player.type);
  });

  console.log(`Game ended in session ${session.id}${winner ? ` - Player ${winner} wins` : ''}`);

  // Clean up session after delay
  setTimeout(() => {
    if (session.gameLoop) {
      clearInterval(session.gameLoop);
    }
    gameSessions.delete(session.id);
    console.log(`Session ${session.id} cleaned up`);
  }, 5000);
}
```

## Event Broadcasting Implementation

### Broadcast Event to Session

```typescript
export function broadcastEventToSession(
  session: GameSession,
  event: string,
  data: Record<string, unknown>
): void {
  const eventMessage: GameDataMessage = {
    type: 'game_data_message',
    data_type: 'game_event',
    data: JSON.stringify({ event, ...data }),
    sessionId: session.id,
    timestamp: Date.now(),
  };

  session.players.forEach((player) => {
    sendMessage(player.ws, eventMessage, player.type);
  });
}
```

## Factory Implementation (`gameSessionFactories.ts`)

### Game Event Message Helper

```typescript
function createGameEventMessage(
  event: string,
  data: Record<string, unknown>,
  sessionId: string
): GameDataMessage {
  return {
    type: 'game_data_message',
    data_type: 'game_event',
    data: JSON.stringify({ event, ...data }),
    sessionId,
    timestamp: Date.now(),
  };
}
```

### Snake Game Session Factory

```typescript
export function createSnakeGameSession(): SnakeGameSession {
  const session: Partial<SnakeGameSession> = {
    id: uuidv4(),
    players: new Map(),
    lastUpdate: Date.now(),
  };

  const handleGameEvent = (event: string, data: Record<string, unknown>) => {
    if (!session.id || !session.players) {
      console.log('ERROR - Missing session properties');
      return;
    }

    console.log('Snake game event:', event, data);

    let gameEventMessage: GameDataMessage;

    if (event === 'direction_changed') {
      // Direction changes are player actions requiring sequence number to be sent
      gameEventMessage = {
        ...createGameEventMessage(event, data, session.id),
        metadata: `seq:${data.sequence}`,
      };
    } else {
      // All other events
      gameEventMessage = createGameEventMessage(event, data, session.id);
    }

    session.players.forEach((player) => {
      sendMessage(player.ws, gameEventMessage, player.type);
    });
  };

  const snakeGame = new AuthoritativeSnakeGame(
    initialSnakeGameConfig,
    handleGameEvent
  );

  // Complete the session object
  const completeSession: SnakeGameSession = {
    ...session,
    game: snakeGame,
  } as SnakeGameSession;

  return completeSession;
}
```

### Game Type Selector

```typescript
export type GameType = 'snake' | 'pacman' | 'mario' | 'tetris';

export function createGameSession(gameType: GameType): GameSession {
  switch (gameType) {
    case 'snake':
      return createSnakeGameSession();
    // case 'pacman':
    //   return createPacmanGameSession();
    // case 'mario':
    //   return createMarioGameSession();
    // case 'tetris':
    //   return createTetrisGameSession();
    default:
      throw new Error(`Unsupported game type: ${gameType}`);
  }
}
```

## Session Statistics Implementation

### Get Session Stats Function

```typescript
export function getSessionStats(): {
  totalSessions: number;
  activeSessions: number;
  waitingSessions: number;
  totalPlayers: number;
} {
  const sessions = Array.from(gameSessions.values());

  const activeSessions = sessions.filter(
    (session) => session.game.getGamePhase() === 'playing'
  ).length;
  const waitingSessions = sessions.filter(
    (session) => session.game.getGamePhase() === 'waiting'
  ).length;
  const totalPlayers = sessions.reduce(
    (sum, session) => sum + session.players.size,
    0
  );

  return {
    totalSessions: gameSessions.size,
    activeSessions,
    waitingSessions,
    totalPlayers,
  };
}
```

## Session Cleanup Implementation

### Cleanup Inactive Sessions

```typescript
export function cleanupInactiveSessions(): void {
  const now = Date.now();
  const INACTIVE_TIMEOUT = 5 * 60 * 1000; // 5 minutes

  const inactiveSessions = Array.from(gameSessions.entries()).filter(
    ([_sessionId, session]) => now - session.lastUpdate > INACTIVE_TIMEOUT
  );

  inactiveSessions.forEach(([sessionId, session]) => {
    console.log(`Cleaning up inactive session: ${sessionId}`);

    // Notify remaining players
    session.players.forEach((player) => {
      // Send status message first
      const timeoutMessage: StatusMessage = {
        type: 'status',
        status: 'session_timeout',
        message: 'Session timed out due to inactivity',
        data: { sessionId: session.id },
        timestamp: Date.now(),
      };
      sendMessage(player.ws, timeoutMessage, player.type);

      // Send game_end command message
      const commandMessage: CommandMessage = {
        type: 'command',
        command: 'game_end',
        data: 'Game end due to session inactivity',
        sessionId: session.id,
        timestamp: Date.now(),
      };
      sendMessage(player.ws, commandMessage, player.type);
    });

    // Clean up
    if (session.gameLoop) {
      clearInterval(session.gameLoop);
    }
    gameSessions.delete(sessionId);
  });
}
```

### Start Session Cleanup

```typescript
export function startSessionCleanup(): void {
  setInterval(cleanupInactiveSessions, 60000); // Check every minute
}
```

## Virtual Grid System Implementation

### Coordinate Validation Functions (`helperFunctions.ts`)

```typescript
export function isValidTileSize(tileSize: number): boolean {
  return (
    Number.isInteger(tileSize) &&
    tileSize > 0 &&
    tileSize % TILE_SIZE_BASE === 0  // TILE_SIZE_BASE = 8
  );
}

export function getMinCanvasSize(deviceTileSize: number): {
  width: number;
  height: number;
} {
  if (!isValidTileSize(deviceTileSize)) {
    throw new Error(`Invalid device tile size: ${deviceTileSize}`);
  }

  return {
    width: BOARD_WIDTH * deviceTileSize,   // 40 * deviceTileSize
    height: BOARD_HEIGHT * deviceTileSize, // 30 * deviceTileSize
  };
}
```

### Coordinate Conversion Implementation

```typescript
// Convert server coordinates (8px units) to client display coordinates
export function serverToDeviceCoords(
  serverCoord: number, 
  deviceTileSize: number
): number {
  if (!isValidTileSize(deviceTileSize)) {
    throw new Error(`Invalid device tile size: ${deviceTileSize}`);
  }
  return serverCoord * deviceTileSize;
}

// Convert client display coordinates to server coordinates (8px units)
export function deviceToServerCoords(
  deviceCoord: number, 
  deviceTileSize: number
): number {
  if (!isValidTileSize(deviceTileSize)) {
    throw new Error(`Invalid device tile size: ${deviceTileSize}`);
  }
  return Math.floor(deviceCoord / deviceTileSize);
}
```

### Tile Size Validation Handler

```typescript
export function handleTileSizeValidation(
  tileSizeMessage: TileSizeValidationMessage | null,
  validation: TileSizeValidation,
  clientId: string
): void {
  const client = clients.get(clientId);
  if (!client) {
    console.error(`Client ${clientId} not found for tile size validation`);
    return;
  }

  let responseMessage: StatusMessage;

  if (validation.valid && tileSizeMessage) {
    // Accept tile size - client can now receive 8px coordinates and scale them
    client.tileSize = tileSizeMessage.tileSize;
    client.validated = true;

    responseMessage = {
      type: 'status',
      status: 'tile_size_response',
      message: `TILE_SIZE ${tileSizeMessage.tileSize} accepted`,
      data: 'tile_size_accepted',
      timestamp: Date.now(),
    };

    console.log(`Client ${clientId} TILE_SIZE accepted: ${tileSizeMessage.tileSize}`);
  } else {
    // Reject tile size
    client.validated = false;

    responseMessage = {
      type: 'status',
      status: 'tile_size_response',
      message: validation.reason || 'Invalid TILE_SIZE',
      data: 'tile_size_rejected',
      timestamp: Date.now(),
    };

    console.log(`Client ${clientId} TILE_SIZE rejected: ${validation.reason}`);
  }

  // Send validation response
  sendMessage(client.ws, responseMessage, client.type);

  // If accepted, proceed to session assignment
  if (validation.valid) {
    setTimeout(() => {
      assignPlayerToSession(client);
    }, 100);
  }
}
```

## Authoritative Game Interface Implementation (`AuthoritativeGame.ts`)

### Generic Game Interface with Virtual Grid Support

```typescript
export interface AuthoritativeGame<
  TGameState extends BaseGameState = BaseGameState,
> {
  addPlayer(
    clientId: string,
    playerId: number
  ): { success: boolean; playerId?: number };
  removePlayer(clientId: string): void;
  processPlayerInput(clientId: string, input: unknown): boolean;

  startGame(): void;
  tick(): void;
  forceEndGame(): void;

  // Type-safe state access - all coordinates in 8-pixel units
  getGameState(): TGameState;
  getGamePhase(): TGameState['gamePhase'];
  getPlayerCount(): number;
  isGameActive(): boolean;
  formatGameStateData(): string; // Returns coordinates in 8-pixel grid units
  getTargetScore(): number;
}
```

### Base Game State Interface

```typescript
interface BaseGameState {
  gamePhase: 'waiting' | 'playing' | 'ended';
}
```

**Virtual Grid Integration**: All game implementations work in 8-pixel coordinate units, with client scaling handled automatically by the communication protocol layer.
```

### Game State Broadcasting with Virtual Grid

```typescript
export function sendGameStateToPlayer(client: Client, session: GameSession): void {
  // Game state data is in universal 8-pixel coordinates
  const gameStateData = session.game.formatGameStateData();
  const targetScore = session.game.getTargetScore();

  const gameStateMessage: GameDataMessage = {
    type: 'game_data_message',
    data_type: 'game_state',
    data: `${gameStateData};target_score: ${targetScore}`,
    player_id: client.playerId?.toString(),
    clientId: client.id,
    sessionId: session.id,
    timestamp: Date.now(),
  };

  console.log('Sending game state to player: ', client.playerId);
  
  // Client will receive 8-pixel coordinates and scale using their validated tile_size
  sendMessage(client.ws, gameStateMessage, client.type);
}

export function broadcastGameStateToSession(session: GameSession): void {
  // All coordinates in universal 8-pixel units
  const gameStateData = session.game.formatGameStateData();

  const gameStateMessage: GameDataMessage = {
    type: 'game_data_message',
    data_type: 'game_state',
    data: gameStateData,
    sessionId: session.id,
    timestamp: Date.now(),
  };

  // Each client scales coordinates according to their tile_size
  for (const [, client] of session.players) {
    sendMessage(client.ws, gameStateMessage, client.type);
  }
}
```

## Factory Implementation (`gameSessionFactories.ts`)

### Game Type Enumeration

```typescript
export type GameType = 'snake' | 'pacman' | 'mario' | 'tetris';
```

### Factory Selector Implementation

```typescript
export function createGameSession(gameType: GameType): GameSession {
  switch (gameType) {
    case 'snake':
      return createSnakeGameSession();
    // case 'pacman':
    //   return createPacmanGameSession();
    // case 'mario':
    //   return createMarioGameSession();
    // case 'tetris':
    //   return createTetrisGameSession();
    default:
      throw new Error(`Unsupported game type: ${gameType}`);
  }
}
```

**Virtual Grid Benefit**: All game types automatically inherit cross-platform support through the universal coordinate system - no additional code needed for multi-device compatibility.