# Server Implementation

This document details the actual implementation of the server architecture for the multiplayer arcade backend, covering the specific code structure, functions, and configurations used.

## Core Server Setup (`index.ts`)

### Express Application Configuration

```typescript
const app = express();
const PORT = process.env.PORT || 3001;

// Security and middleware
app.use(helmet());
app.use(cors());
app.use(express.json());
```

**Implemented Features**:

- **Helmet**: Adds security headers to HTTP responses
- **CORS**: Enables cross-origin requests from web clients
- **JSON Parser**: Built-in Express middleware for parsing JSON request bodies

### API Endpoints

**Status Endpoint**:

```typescript
app.get("/api/status", (req, res) => {
  res.json({ status: "ok", message: "Backend server is running" });
});
```

**Games Endpoint**:

```typescript
app.get("/api/games", (req, res) => {
  res.json({ games: ["snake", "pacman", "mario"] });
});
```

### Server Initialization

```typescript
// Create HTTP server from Express app
const server = http.createServer(app);

// Create WebSocket server attached to the HTTP server
const wss = new WebSocketServer({ server });

// Set up WebSocket handlers
setupWebSocketServer(wss);

// Start server
server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
  console.log(`WebSocket server running on ws://localhost:${PORT}`);
});
```

**Implementation Details**:

- Single port for both HTTP and WebSocket traffic
- WebSocket server attached to HTTP server instance
- Console logging for server startup confirmation

### Graceful Shutdown Implementation

```typescript
process.on("SIGTERM", () => {
  console.log("\nSIGTERM signal received: closing HTTP server");
  server.close(() => {
    console.log("HTTP server closed\n");
    process.exit(0);
  });
});
```

## WebSocket Connection Management (`websocket.ts`)

### Client Storage Structure

```typescript
export const clients: Map<string, Client> = new Map();
```

**Client Interface**:

```typescript
interface Client {
  id: string;
  ws: WebSocket;
  type: ClientType;
  playerId?: number;
  gameSessionId?: string;
  tileSize?: number;
  validated: boolean;
}
```

### Connection Handler Implementation

```typescript
wss.on("connection", (ws: WebSocket, req: IncomingMessage) => {
  const clientId = uuidv4();
  const userAgent = req.headers["user-agent"] || "";
  const url = new URL(req.url || "", `http://${req.headers.host}`);

  const clientType = determineClientType(userAgent, url);

  const client: Client = {
    id: clientId,
    ws,
    type: clientType,
    validated: false,
  };

  clients.set(clientId, client);
  console.log(`Client ${clientId} connected as ${clientType}`);
});
```

### Client Type Detection Implementation

```typescript
export function determineClientType(userAgent: string, url: URL): ClientType {
  // Check URL query parameter first
  const clientType = url.searchParams.get("client");
  if (clientType === "esp32") return "esp32";
  if (clientType === "mobile") return "mobile";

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

  // Default to web
  return "web";
}
```

### Message Routing Setup

```typescript
ws.on("message", (data: WebSocket.Data) => {
  receiveAndRouteMessage(data, client.type, clientId, {
    onCommand: handleCommand,
    onGameData: handleGameData,
    onChat: handleChatMessage,
    onTileSizeValidation: handleTileSizeValidation,
    onConnection: (msg, id) =>
      console.log(`Connection message from ${id}: ${msg.message}`),
    onStatus: (msg, id) =>
      console.log(`Status message from ${id}: ${msg.status}`),
    onError: (msg, id) => console.error(`Error from ${id}:`, msg),
    onPing: (msg, id) => console.log(`Ping from ${id}`),
    onUnknown: (msg, id) =>
      console.log(`Unknown message type from ${id}:`, msg.type),
  });
});
```

### Disconnect Handling Implementation

```typescript
ws.on("close", () => {
  console.log(`Client ${clientId} disconnected`);
  handleDisconnect(clientId);
  clients.delete(clientId);
});

ws.on("error", (error) => {
  console.error(`WebSocket error for client ${clientId}:`, error);
});
```

### Disconnect Processing (`helperFunctions.ts`)

```typescript
export function handleDisconnect(clientId: string): void {
  const client = clients.get(clientId);
  if (!client?.gameSessionId) return;

  const session = gameSessions.get(client.gameSessionId);
  if (!session) return;

  // Remove from authoritative game
  session.game.removePlayer(clientId);

  // Remove from session
  if (client.playerId) {
    session.players.delete(client.playerId);
  }

  console.log(
    `Player ${client.playerId} removed from session ${client.gameSessionId}`
  );

  // End game if active
  if (session.game.getGamePhase() === "playing") {
    endGameSession(session);
  }
}
```

## Message Sending Implementation (`helperFunctions.ts`)

### Protocol-Specific Message Sending

```typescript
export function sendMessage(
  ws: WebSocket,
  message: GameMessage,
  clientType: ClientType
) {
  try {
    // Check WebSocket state before sending
    if (ws.readyState !== WebSocket.OPEN) {
      console.log(
        `Cannot send message - WebSocket state: ${
          ws.readyState
        } (${getWebSocketState(ws.readyState)})`
      );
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

### WebSocket State Helper

```typescript
function getWebSocketState(state: number): string {
  switch (state) {
    case WebSocket.CONNECTING:
      return "CONNECTING";
    case WebSocket.OPEN:
      return "OPEN";
    case WebSocket.CLOSING:
      return "CLOSING";
    case WebSocket.CLOSED:
      return "CLOSED";
    default:
      return "UNKNOWN";
  }
}
```

## Command Processing Implementation

### Command Handler (`helperFunctions.ts`)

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
      // Forward these commands to ESP32 clients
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

## Status Monitoring Implementation

### Server Status Function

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

## Tile Size Validation Implementation

### Validation Logic (`helperFunctions.ts`)

```typescript
export function isValidTileSize(tileSize: number): boolean {
  return (
    Number.isInteger(tileSize) &&
    tileSize > 0 &&
    tileSize % TILE_SIZE_BASE === 0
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
    width: BOARD_WIDTH * deviceTileSize,
    height: BOARD_HEIGHT * deviceTileSize,
  };
}
```

### Coordinate Conversion Functions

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

  // If accepted, proceed to session assignment after delay
  if (validation.valid) {
    setTimeout(() => {
      assignPlayerToSession(client);
    }, 100);
  }
}
```
