## Backend Implementation

This document provides detailed implementation details of the multiplayer arcade backend server, showcasing how the design patterns and architecture are realized in code.

## Implementation Overview

The backend implementation demonstrates practical application of server-authoritative multiplayer gaming with real-time WebSocket communication. Built with Node.js, Express, and TypeScript, it provides a robust foundation for cross-platform multiplayer experiences.

## Core Server Implementation

### Entry Point Setup (`index.ts`)

**Server Initialization**:

```typescript
import express from "express";
import http from "http";
import { WebSocketServer } from "ws";
import { setupWebSocketServer } from "./websocket";

// Create Express app with middleware
const app = express();
app.use(helmet());
app.use(cors());
app.use(express.json());

// Create HTTP server and attach WebSocket server
const server = http.createServer(app);
const wss = new WebSocketServer({ server });

// Initialize WebSocket handlers
setupWebSocketServer(wss);

// Start server with graceful shutdown handling
server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

**Implementation Features**:

- **Security Middleware**: Helmet for security headers, CORS for cross-origin requests
- **WebSocket Integration**: WebSocket server attached to HTTP server
- **Graceful Shutdown**: SIGTERM handling for clean server termination
- **API Endpoints**: RESTful routes for server status and game information

## WebSocket Server Implementation

### Connection Management (`websocket.ts`)

**Client Connection Handling**:

```typescript
export const clients: Map<string, Client> = new Map();

wss.on("connection", (ws: WebSocket, request) => {
  // Generate unique client identifier
  const clientId = uuidv4();

  // Determine client type from headers
  const userAgent = request.headers["user-agent"] || "";
  const url = new URL(request.url || "", `http://${request.headers.host}`);
  const clientType = determineClientType(userAgent, url);

  // Create client object
  const client: Client = {
    id: clientId,
    ws,
    type: clientType,
    validated: false,
  };

  clients.set(clientId, client);
});
```

**Client Type Detection Implementation**:

```typescript
export function determineClientType(userAgent: string, url: URL): ClientType {
  // Check URL query parameter first
  const clientType = url.searchParams.get("client");
  if (clientType === "esp32") return "esp32";

  // Check User-Agent for ESP32 identification
  if (
    userAgent.includes("ESP32") ||
    userAgent.includes("esp-websocket-client")
  ) {
    return "esp32";
  }

  // Check for mobile browsers
  if (
    /Android|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(userAgent)
  ) {
    return "mobile";
  }

  return "web";
}
```

### Message Processing Implementation

**Protocol-Aware Message Sending**:

```typescript
export function sendMessage(
  ws: WebSocket,
  message: GameMessage,
  clientType: ClientType
) {
  try {
    if (ws.readyState !== WebSocket.OPEN) {
      console.log(`Cannot send message - WebSocket state: ${ws.readyState}`);
      return;
    }

    if (clientType === "esp32") {
      // Send MessagePack binary data to ESP32
      const buffer = encode(message);
      ws.send(buffer);
    } else {
      // Send JSON to web/mobile clients
      const jsonString = JSON.stringify(message);
      ws.send(jsonString);
    }
  } catch (error) {
    console.error(`Failed to send message to ${clientType} client:`, error);
  }
}
```

**Message Reception and Parsing**:

```typescript
ws.on("message", (data) => {
  const routingStatus = routeMessage(data, client.type, clientId, {
    onCommand: handleCommand,
    onGameData: handleGameData,
    onChat: handleChatMessage,
    onConnection: handleConnectionMessage,
    onTileSizeValidation: handleTileSizeValidation,
  });
});
```

## Message Router Implementation

### Type-Safe Message Routing (`messageRouter.ts`)

**Comprehensive Message Processing**:

```typescript
export function receiveAndRouteMessage(
  data: WebSocket.Data,
  clientType: ClientType,
  clientId: string,
  handlers: MessageHandlers
): RoutingResult {
  const message = receiveMessage(data, clientType);

  if (!message) {
    return {
      success: false,
      messageType: "unknown",
      handlerCalled: null,
      error: `Failed to parse message from client ${clientId}`,
    };
  }

  // Route based on message type
  switch (message.type) {
    case "tile_size_validation":
      const tileSizeValidation = parseTileSizeValidationMessage(message);
      if (handlers.onTileSizeValidation) {
        handlers.onTileSizeValidation(
          tileSizeValidation.message,
          tileSizeValidation.validation,
          clientId
        );
      }
      return {
        success: true,
        handlerCalled: "onTileSizeValidation",
        messageType: message.type,
      };

    case "command":
      const commandMsg = parseCommandMessage(message);
      if (commandMsg && handlers.onCommand) {
        handlers.onCommand(commandMsg, clientId);
        return {
          success: true,
          messageType: message.type,
          handlerCalled: "onCommand",
        };
      }
      break;

    case "game_data_message":
      const gameDataMsg = parseGameDataMessage(message);
      if (gameDataMsg && handlers.onGameData) {
        handlers.onGameData(gameDataMsg, clientId);
        return {
          success: true,
          messageType: message.type,
          handlerCalled: "onGameData",
        };
      }
      break;
  }

  return {
    success: false,
    messageType: message.type,
    handlerCalled: null,
    error: `No handler found for ${message.type}`,
  };
}
```

### Message Parser Implementation (`messageParser.ts`)

**Multi-Protocol Message Parsing**:

```typescript
export function receiveMessage(
  data: WebSocket.Data,
  clientType: ClientType
): GameMessage | null {
  try {
    let parsedMessage: unknown;

    if (clientType === "esp32") {
      // Handle MessagePack binary data from ESP32
      if (Buffer.isBuffer(data)) {
        parsedMessage = decode(data);
      } else if (data instanceof ArrayBuffer) {
        parsedMessage = decode(new Uint8Array(data));
      } else {
        console.error("Expected binary data from ESP32 client");
        return null;
      }
    } else {
      // Handle JSON string data from web/mobile clients
      if (typeof data === "string") {
        parsedMessage = JSON.parse(data);
      } else if (Buffer.isBuffer(data)) {
        const jsonString = data.toString("utf8");
        parsedMessage = JSON.parse(jsonString);
      } else {
        console.error(`Expected JSON string from ${clientType} client`);
        return null;
      }
    }

    // Validate message structure
    if (!isValidGameMessage(parsedMessage)) {
      console.error("Invalid message structure:", parsedMessage);
      return null;
    }

    // Add timestamp if missing
    if (!parsedMessage.timestamp) {
      (parsedMessage as GameMessage).timestamp = Date.now();
    }

    return parsedMessage as GameMessage;
  } catch (error) {
    console.error(`Failed to parse message from ${clientType} client:`, error);
    return null;
  }
}
```

**Message Validation Implementation**:

```typescript
function isValidGameMessage(obj: unknown): obj is GameMessage {
  if (!isValidBaseMessage(obj)) return false;

  const message = obj;

  // Type-specific validation
  switch (message.type) {
    case "command":
      return (
        "command" in message &&
        typeof message.command === "string" &&
        (!("parameters" in message) || typeof message.parameters === "object")
      );

    case "game_data_message":
      return (
        "data_type" in message &&
        "data" in message &&
        typeof message.data_type === "string" &&
        typeof message.data === "string"
      );

    case "chat_message":
      return "message" in message && typeof message.message === "string";

    default:
      return true; // Allow unknown message types with basic structure
  }
}
```

## Game Session Management Implementation

### Session Lifecycle Management (`gameSessionManagement.ts`)

**Session Discovery and Creation**:

```typescript
export function findOrCreateGameSession(): GameSession {
  // Try to find a session that needs players
  const availableSession = Array.from(gameSessions.values()).find(
    (session) =>
      session.players.size < 2 && session.game.getGamePhase() === "waiting"
  );

  if (availableSession) {
    return availableSession;
  }

  // Create new session using factory function
  const newSession = createSnakeGameSession();
  gameSessions.set(newSession.id, newSession);
  console.log(`Created new game session: ${newSession.id}`);
  return newSession;
}
```

**Player Assignment Implementation**:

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
  }

  // Update client info
  client.playerId = playerId;
  client.gameSessionId = session.id;

  // Add to session and authoritative game
  session.players.set(playerId, client);
  const result = session.game.addPlayer(client.id, playerId);

  // Send player assignment message
  const assignmentMessage: StatusMessage = {
    type: "status",
    status: "player_assignment",
    message: `You are Player ${playerId}`,
    data: {
      playerId: playerId,
      sessionId: session.id,
      playerCount: session.players.size,
    },
    timestamp: Date.now(),
  };

  sendMessage(client.ws, assignmentMessage, client.type);

  // Check if game can start
  if (session.players.size === 2) {
    startGameSession(session);
  }
}
```

**Game Loop Implementation**:

```typescript
function startGameLoop(session: GameSession): void {
  if (session.gameLoop) {
    clearInterval(session.gameLoop);
  }

  session.gameLoop = setInterval(() => {
    updateGameSession(session);
  }, 100); // Update every 100ms
}

function updateGameSession(session: GameSession): void {
  if (session.game.getGamePhase() !== "playing") {
    return;
  }

  // Let the authoritative game handle the update
  session.game.tick();
  session.lastUpdate = Date.now();

  // Increment broadcast counter
  session.stateBroadcastCounter++;

  // Broadcast updated state every 20 ticks (2 seconds)
  if (session.stateBroadcastCounter >= 20) {
    broadcastGameStateToSession(session);
    session.stateBroadcastCounter = 0;
  }

  // Check if game ended
  if (session.game.getGamePhase() === "ended") {
    endGameSession(session);
  }
}
```

## Authoritative Game Implementation

### Snake Game Logic (`AuthoritativeSnakeGame.ts`)

**Game State Management**:

```typescript
export class AuthoritativeSnakeGame
  implements AuthoritativeGame<SnakeGameState>
{
  private gameState: SnakeGameState;
  private config: GameConfig;
  private eventCallback?: (
    event: string,
    data: Record<string, unknown>
  ) => void;
  private inputSequence: number = 0;

  constructor(
    config: Partial<GameConfig> = {},
    eventCallback?: (event: string, data: Record<string, unknown>) => void
  ) {
    this.config = { ...initialSnakeGameConfig, ...config };
    this.eventCallback = eventCallback;

    // Initialize game state in 8-pixel units
    this.gameState = {
      players: new Map(),
      food: { x: 0, y: 0 },
      scores: {},
      gamePhase: "waiting",
      targetScore: this.config.targetScore,
    };

    this.gameState.food = this.generateFood();
  }
}
```

**Player Management Implementation**:

```typescript
addPlayer(clientId: string, playerId: number): { success: boolean; playerId?: number } {
  if (this.gameState.players.size >= this.config.maxPlayers) {
    return { success: false };
  }

  // Diagonal starting positions for maximum separation
  const startPositions = {
    1: { x: 2, y: 2, direction: DIR_RIGHT, length: 1 },
    2: { x: 37, y: 27, direction: DIR_LEFT, length: 1 }
  };

  const position = startPositions[playerId as 1 | 2];
  if (!position) return { success: false };

  this.gameState.players.set(clientId, {
    id: clientId,
    playerId,
    x: position.x,
    y: position.y,
    direction: position.direction,
    length: position.length,
    body: [{ x: position.x, y: position.y }],
    alive: true,
    lastInputTime: Date.now(),
  });

  this.gameState.scores[playerId] = 0;
  return { success: true, playerId };
}
```

**Input Processing Implementation**:

```typescript
processPlayerInput(clientId: string, input: unknown): boolean {
  if (typeof input !== 'number') return false;

  const direction = input;
  const player = this.gameState.players.get(clientId);
  if (!player || !player.alive || this.gameState.gamePhase !== 'playing') {
    return false;
  }

  // Validate direction
  if (direction < DIR_RIGHT || direction > DIR_UP) return false;

  // Prevent reversing into self
  if (direction === SNAKE_GAME_OPPOSITES[player.direction]) return false;

  // Rate limiting
  const now = Date.now();
  if (now - player.lastInputTime < 50) return false;

  player.direction = direction;
  this.inputSequence++;
  player.lastInputTime = now;

  // Emit direction change event
  this.emitEvent('direction_changed', {
    playerId: player.playerId,
    direction,
    sequence: this.inputSequence,
  });

  return true;
}
```

**Game Loop Implementation**:

```typescript
private gameLoop(): void {
  for (const [clientId, player] of this.gameState.players) {
    if (!player.alive) continue;

    this.movePlayer(player);
    this.checkCollisions(player, clientId);
  }

  // Check win conditions
  const alivePlayers = Array.from(this.gameState.players.values()).filter(p => p.alive);
  const hasScoreWinner = Object.values(this.gameState.scores).some(
    score => score >= this.gameState.targetScore
  );

  if (alivePlayers.length <= 1 || hasScoreWinner) {
    this.endGame();
    return;
  }
}

private movePlayer(player: PlayerSnakeState): void {
  // Move by 1 grid unit
  switch (player.direction) {
    case DIR_UP: player.y--; break;
    case DIR_RIGHT: player.x++; break;
    case DIR_DOWN: player.y++; break;
    case DIR_LEFT: player.x--; break;
  }

  // Handle wrapping
  if (player.x < 0) player.x = this.config.boardWidth - 1;
  else if (player.x >= this.config.boardWidth) player.x = 0;

  if (player.y < 0) player.y = this.config.boardHeight - 1;
  else if (player.y >= this.config.boardHeight) player.y = 0;

  // Add new head to body
  player.body.unshift({ x: player.x, y: player.y });

  // Remove tail unless we just ate food
  if (player.body.length > player.length) {
    player.body.pop();
  }
}
```

**Collision Detection Implementation**:

```typescript
private checkCollisions(player: PlayerSnakeState, clientId: string): void {
  // Self collision
  if (player.length > 1) {
    for (let i = 1; i < player.body.length; i++) {
      if (player.x === player.body[i].x && player.y === player.body[i].y) {
        player.alive = false;
        this.emitEvent('collision', {
          playerId: player.playerId,
          cause: 'self',
        });
        return;
      }
    }
  }

  // Other player collision
  for (const [otherClientId, otherPlayer] of this.gameState.players) {
    if (otherClientId === clientId || !otherPlayer.alive) continue;

    for (const segment of otherPlayer.body) {
      if (player.x === segment.x && player.y === segment.y) {
        player.alive = false;
        this.emitEvent('collision', {
          playerId: player.playerId,
          cause: 'opponent',
        });
        return;
      }
    }
  }

  // Food collision
  if (player.x === this.gameState.food.x && player.y === this.gameState.food.y) {
    player.length++;
    this.gameState.scores[player.playerId]++;
    this.gameState.food = this.generateFood();

    this.emitEvent('food_eaten', {
      playerId: player.playerId,
      newFoodX: this.gameState.food.x,
      newFoodY: this.gameState.food.y,
    });
  }
}
```

## Factory Pattern Implementation

### Game Session Factory (`gameSessionFactories.ts`)

**Snake Game Session Creation**:

```typescript
export function createSnakeGameSession(): SnakeGameSession {
  const session: Partial<SnakeGameSession> = {
    id: uuidv4(),
    players: new Map(),
    lastUpdate: Date.now(),
  };

  // Event handler for game events
  const handleGameEvent = (event: string, data: Record<string, unknown>) => {
    if (!session.id || !session.players) return;

    let gameEventMessage: GameDataMessage;

    if (event === "direction_changed") {
      // Direction changes require sequence number
      gameEventMessage = {
        ...createGameEventMessage(event, data, session.id),
        metadata: `seq:${data.sequence}`,
      };
    } else {
      gameEventMessage = createGameEventMessage(event, data, session.id);
    }

    session.players.forEach((player) => {
      sendMessage(player.ws, gameEventMessage, player.type);
    });
  };

  // Create authoritative game with event callback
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

**Extensible Factory Selector**:

```typescript
export type GameType = "snake" | "pacman" | "mario" | "tetris";

export function createGameSession(gameType: GameType): GameSession {
  switch (gameType) {
    case "snake":
      return createSnakeGameSession();
    // Future game types can be added here
    default:
      throw new Error(`Unsupported game type: ${gameType}`);
  }
}
```

## Helper Functions Implementation

### Game Data Processing (`helperFunctions.ts`)

**Secure Game Data Handling**:

```typescript
export function handleGameData(
  gameMessage: GameDataMessage,
  clientId: string
): void {
  const client = clients.get(clientId);
  if (!client?.gameSessionId) {
    console.warn(`Client ${clientId} rejected - not in session`);
    return;
  }

  // ONLY accept player_action from clients (security)
  if (gameMessage.data_type !== "player_action") {
    console.warn(
      `Client ${clientId} sent unauthorized ${gameMessage.data_type} - rejected`
    );
    return;
  }

  const session = gameSessions.get(client.gameSessionId);
  if (!session) {
    console.error(
      `Session ${client.gameSessionId} not found for client ${clientId}`
    );
    return;
  }

  // Only process actions during active gameplay
  if (session.game.getGamePhase() !== "playing") {
    console.log(
      `Ignoring action - game phase is ${session.game.getGamePhase()}`
    );
    return;
  }

  // Parse and validate the player action
  const actionData = gameMessage.data as string;
  const directionMatch = actionData.match(/direction:(\d+)/);

  if (directionMatch) {
    const newDirection = parseInt(directionMatch[1]);

    // Process input through authoritative game
    const success = session.game.processPlayerInput(client.id, newDirection);

    if (success) {
      session.lastUpdate = Date.now();
      console.log(
        `Player ${client.playerId} changed direction to ${newDirection}`
      );
    } else {
      console.warn(
        `Invalid direction ${newDirection} from player ${client.playerId}`
      );
    }
  } else {
    console.warn(
      `Invalid action format from client ${clientId}: ${actionData}`
    );
  }
}
```

**Command Processing Implementation**:

```typescript
export function handleCommand(
  commandMessage: CommandMessage,
  clientId: string
): void {
  console.log(`Received command "${commandMessage.command}" from ${clientId}`);

  const client = clients.get(clientId);
  if (!client) return;

  switch (commandMessage.command) {
    case "getClients":
      // Send list of connected clients
      const clientList = Array.from(clients.values()).map((c) => ({
        id: c.id,
        type: c.type,
        playerId: c.playerId,
        gameSessionId: c.gameSessionId,
      }));

      const response: ClientListMessage = {
        type: "clientList",
        clients: clientList,
        timestamp: Date.now(),
      };

      sendMessage(client.ws, response, client.type);
      break;

    case "getSessionStats":
      // Send session statistics
      const stats = getSessionStats();
      const statsMessage: SessionStatsMessage = {
        type: "session_stats",
        data: stats,
        timestamp: Date.now(),
      };

      sendMessage(client.ws, statsMessage, client.type);
      break;

    case "restart":
    case "sleep":
    case "update":
      // Forward commands to ESP32 clients
      clients.forEach((targetClient) => {
        if (
          targetClient.type === "esp32" &&
          targetClient.ws.readyState === WebSocket.OPEN
        ) {
          sendMessage(targetClient.ws, commandMessage, targetClient.type);
        }
      });
      break;

    default:
      console.log(`Unhandled command: ${commandMessage.command}`);
  }
}
```

### Tile Size Validation Implementation

**Hardware Compatibility Validation**:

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

  if (validation && tileSizeMessage) {
    // Accept tile size
    client.tileSize = tileSizeMessage.tileSize;
    client.validated = true;

    responseMessage = {
      type: "status",
      status: "tile_size_response",
      message: `TILE_SIZE ${tileSizeMessage.tileSize} accepted`,
      data: "tile_size_accepted",
      timestamp: Date.now(),
    };

    console.log(
      `Client ${clientId} TILE_SIZE accepted: ${tileSizeMessage.tileSize}`
    );
  } else {
    // Reject tile size
    client.validated = false;

    responseMessage = {
      type: "status",
      status: "tile_size_response",
      message: validation.reason || "Invalid TILE_SIZE",
      data: "tile_size_rejected",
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

### Coordinate Conversion Utilities

**Server-Client Coordinate Mapping**:

```typescript
export function serverToDeviceCoords(
  serverCoord: number,
  deviceTileSize: number
): number {
  if (!isValidTileSize(deviceTileSize)) {
    throw new Error(`Invalid device tile size: ${deviceTileSize}`);
  }
  return serverCoord * deviceTileSize;
}

export function deviceToServerCoords(
  deviceCoord: number,
  deviceTileSize: number
): number {
  if (!isValidTileSize(deviceTileSize)) {
    throw new Error(`Invalid device tile size: ${deviceTileSize}`);
  }
  return Math.floor(deviceCoord / deviceTileSize);
}

export function isValidTileSize(tileSize: number): boolean {
  return (
    Number.isInteger(tileSize) &&
    tileSize > 0 &&
    tileSize % TILE_SIZE_BASE === 0
  );
}
```

## State Broadcasting Implementation

### Game State Synchronization

**Formatted Game State Broadcasting**:

```typescript
export function broadcastGameStateToSession(session: GameSession): void {
  const gameStateData = session.game.formatGameStateData();

  const gameStateMessage: GameDataMessage = {
    type: "game_data_message",
    data_type: "game_state",
    data: gameStateData,
    sessionId: session.id,
    timestamp: Date.now(),
  };

  for (const [, client] of session.players) {
    sendMessage(client.ws, gameStateMessage, client.type);
  }
}
```

**Game State Formatting (Snake Game)**:

```typescript
formatGameStateData(): string {
  const players = Array.from(this.gameState.players.entries());
  const p1Entry = players.find(([_clientId, player]) => player.playerId === 1);
  const p2Entry = players.find(([_clientId, player]) => player.playerId === 2);

  // Send non-movement data in 8-pixel units
  const p1Data = p1Entry
    ? `p1:len:${p1Entry[1].length},alive:${p1Entry[1].alive ? 1 : 0}`
    : 'p1:len:0,alive:0';

  const p2Data = p2Entry
    ? `p2:len:${p2Entry[1].length},alive:${p2Entry[1].alive ? 1 : 0}`
    : 'p2:len:0,alive:0';

  // Food coordinates in 8-pixel units
  const foodData = `food:x:${this.gameState.food.x},y:${this.gameState.food.y}`;

  const scores = players.map(
    ([_clientId, player]) => this.gameState.scores[player.playerId] || 0
  );
  const scoresData = `scores:${scores.join(',')}`;

  return `${p1Data};${p2Data};${foodData};${scoresData}`;
}
```

### Event Broadcasting Implementation

**Real-time Event Distribution**:

```typescript
export function broadcastEventToSession(
  session: GameSession,
  event: string,
  data: Record<string, unknown>
): void {
  const eventMessage: GameDataMessage = {
    type: "game_data_message",
    data_type: "game_event",
    data: JSON.stringify({ event, ...data }),
    sessionId: session.id,
    timestamp: Date.now(),
  };

  session.players.forEach((player) => {
    sendMessage(player.ws, eventMessage, player.type);
  });
}
```

## Disconnection Handling Implementation

### Graceful Player Disconnection

**Connection Cleanup Process**:

```typescript
function handlePlayerDisconnection(client: Client): void {
  if (!client.gameSessionId || !client.playerId) return;

  const session = gameSessions.get(client.gameSessionId);
  if (!session) return;

  console.log(
    `Player ${client.playerId} disconnecting from session ${client.gameSessionId}`
  );

  // Remove player from session and authoritative game
  session.players.delete(client.playerId);
  session.game.removePlayer(client.id);

  // Notify remaining players
  if (session.players.size > 0) {
    const disconnectMessage: StatusMessage = {
      type: "status",
      status: "opponent_disconnected",
      message: `Player ${client.playerId} disconnected`,
      data: {
        playerId: client.playerId,
        sessionId: session.id,
        playerCount: session.players.size,
      },
      timestamp: Date.now(),
    };

    session.players.forEach((player) => {
      sendMessage(player.ws, disconnectMessage, player.type);
    });

    // Game automatically handles player removal
    if (session.game.getGamePhase() === "playing") {
      console.log(
        `Game may end in session ${session.id} due to player disconnection`
      );
    }
  }

  // Clean up empty sessions
  if (session.players.size === 0) {
    if (session.gameLoop) {
      clearInterval(session.gameLoop);
    }
    gameSessions.delete(client.gameSessionId);
    console.log(`Removed empty session ${client.gameSessionId}`);
  }
}
```

## Session Cleanup Implementation

### Automatic Resource Management

**Inactive Session Cleanup**:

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
      const timeoutMessage: StatusMessage = {
        type: "status",
        status: "session_timeout",
        message: "Session timed out due to inactivity",
        data: { sessionId: session.id },
        timestamp: Date.now(),
      };
      sendMessage(player.ws, timeoutMessage, player.type);

      const commandMessage: CommandMessage = {
        type: "command",
        command: "game_end",
        data: "Game end due to session inactivity",
        sessionId: session.id,
        timestamp: Date.now(),
      };
      sendMessage(player.ws, commandMessage, player.type);
    });

    // Clean up resources
    if (session.gameLoop) {
      clearInterval(session.gameLoop);
    }
    gameSessions.delete(sessionId);
  });
}

// Start periodic cleanup
export function startSessionCleanup(): void {
  setInterval(cleanupInactiveSessions, 60000); // Check every minute
}
```

## Performance and Monitoring Implementation

### Session Statistics

**Real-time Session Monitoring**:

```typescript
export function getSessionStats(): {
  totalSessions: number;
  activeSessions: number;
  waitingSessions: number;
  totalPlayers: number;
} {
  const sessions = Array.from(gameSessions.values());

  const activeSessions = sessions.filter(
    (session) => session.game.getGamePhase() === "playing"
  ).length;

  const waitingSessions = sessions.filter(
    (session) => session.game.getGamePhase() === "waiting"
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

**Detailed Server Status**:

```typescript
export function getDetailedServerStatus(): {
  totalClients: number;
  clientsByType: Record<ClientType, number>;
  sessionStats: ReturnType<typeof getSessionStats>;
  clientsInSessions: number;
  clientsWithoutSessions: number;
} {
  const clientsByType: Record<ClientType, number> = {
    web: 0,
    mobile: 0,
    esp32: 0,
  };

  let clientsInSessions = 0;
  let clientsWithoutSessions = 0;

  clients.forEach((client) => {
    clientsByType[client.type]++;

    if (client.gameSessionId) {
      clientsInSessions++;
    } else {
      clientsWithoutSessions++;
    }
  });

  return {
    totalClients: clients.size,
    clientsByType,
    sessionStats: getSessionStats(),
    clientsInSessions,
    clientsWithoutSessions,
  };
}
```

## Security Implementation

### Input Validation and Anti-Cheat

**Multi-Layer Security Validation**:

- **Message Structure Validation**: TypeScript interfaces ensure proper message format
- **Content Validation**: Game-specific input validation prevents invalid moves
- **Rate Limiting**: 50ms minimum between inputs prevents spam
- **Session Validation**: Only authenticated session members can send game data
- **Action Type Filtering**: Only `player_action` messages accepted from clients

**Server Authority Enforcement**:

- All game logic runs on server
- Client input is validated before processing
- Server state is always authoritative
- Clients cannot manipulate scores, positions, or game state

This implementation provides a robust, scalable foundation for real-time multiplayer gaming with comprehensive security, performance monitoring, and graceful error handling.
