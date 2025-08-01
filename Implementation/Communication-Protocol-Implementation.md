# Communication Protocol Implementation

This document details the actual implementation of the communication protocol for the multiplayer arcade backend, covering the specific code for message processing, parsing, and routing.

## Message Parser Implementation (`messageParser.ts`)

### Core Message Parsing Function

```typescript
export function receiveMessage(
  data: WebSocket.Data,
  clientType: ClientType
): GameMessage | null {
  try {
    let parsedMessage: unknown;

    if (clientType === 'esp32') {
      // Handle MessagePack binary data from ESP32
      if (Buffer.isBuffer(data)) {
        parsedMessage = decode(data);
        console.log(`Received ${data.length} bytes as MessagePack from ESP32`);
      } else if (data instanceof ArrayBuffer) {
        parsedMessage = decode(new Uint8Array(data));
        console.log(`Received ${data.byteLength} bytes as ArrayBuffer from ESP32`);
      } else {
        console.error('Expected binary data from ESP32 client but received:', typeof data);
        return null;
      }
    } else {
      // Handle JSON string data from web/mobile clients
      if (typeof data === 'string') {
        parsedMessage = JSON.parse(data) as unknown;
        console.log(`Received ${data.length} chars as JSON from ${clientType}`);
      } else if (Buffer.isBuffer(data)) {
        // Sometimes string data comes as Buffer
        const jsonString = data.toString('utf8');
        parsedMessage = JSON.parse(jsonString) as unknown;
        console.log(`Received ${jsonString.length} chars as JSON (from Buffer) from ${clientType}`);
      } else {
        console.error(`Expected JSON string from ${clientType} client but received:`, typeof data);
        return null;
      }
    }

    // Validate the parsed message structure
    if (!isValidGameMessage(parsedMessage)) {
      console.error('Invalid message structure:', parsedMessage);
      return null;
    }

    // Add timestamp if missing
    if (!parsedMessage.timestamp) {
      (parsedMessage as GameMessage).timestamp = Date.now();
    }

    console.log(`Successfully parsed ${parsedMessage.type} message from ${clientType} client`);
    return parsedMessage as GameMessage;
  } catch (error) {
    console.error(`Failed to parse message from ${clientType} client:`, error);
    console.error('Raw data:', data);
    return null;
  }
}
```

### Message Validation Implementation

```typescript
function isValidBaseMessage(obj: unknown): obj is BaseMessage {
  return (
    typeof obj === 'object' &&
    obj !== null &&
    'type' in obj &&
    typeof (obj as Record<string, unknown>).type === 'string'
  );
}

function isValidGameMessage(obj: unknown): obj is GameMessage {
  if (!isValidBaseMessage(obj)) return false;

  const message = obj;

  // Validate timestamp if present
  if (
    'timestamp' in message &&
    message.timestamp !== undefined &&
    typeof message.timestamp !== 'number'
  ) {
    return false;
  }

  // Type-specific validation based on interfaces
  switch (message.type) {
    case 'connection':
      return (
        'id' in message &&
        'message' in message &&
        typeof message.id === 'string' &&
        typeof message.message === 'string'
      );

    case 'command':
      return (
        'command' in message &&
        typeof message.command === 'string' &&
        (!('parameters' in message) || typeof message.parameters === 'object') &&
        (!('data' in message) || typeof message.data === 'string') &&
        (!('sessionId' in message) || typeof message.sessionId === 'string')
      );

    case 'game_data_message':
      return (
        'data_type' in message &&
        'data' in message &&
        typeof message.data_type === 'string' &&
        typeof message.data === 'string' &&
        (!('player_id' in message) || typeof message.player_id === 'string') &&
        (!('metadata' in message) || typeof message.metadata === 'string') &&
        (!('clientId' in message) || typeof message.clientId === 'string') &&
        (!('sessionId' in message) || typeof message.sessionId === 'string')
      );

    case 'chat_message':
      return 'message' in message && typeof message.message === 'string';

    case 'status':
      return (
        'status' in message &&
        'message' in message &&
        'data' in message &&
        typeof message.status === 'string' &&
        typeof message.message === 'string' &&
        typeof message.data === 'object' &&
        message.data !== null
      );

    case 'clientList':
      return (
        'clients' in message &&
        Array.isArray(message.clients) &&
        message.clients.every(
          (client: unknown) =>
            typeof client === 'object' &&
            client !== null &&
            'id' in client &&
            'type' in client &&
            typeof (client as Record<string, unknown>).id === 'string' &&
            typeof (client as Record<string, unknown>).type === 'string'
        )
      );

    case 'session_stats':
      return (
        'data' in message &&
        typeof message.data === 'object' &&
        message.data !== null &&
        'totalSessions' in (message.data as Record<string, unknown>) &&
        'activeSessions' in (message.data as Record<string, unknown>) &&
        'waitingSessions' in (message.data as Record<string, unknown>) &&
        'totalPlayers' in (message.data as Record<string, unknown>)
      );

    case 'game_state':
      return (
        'data_type' in message &&
        'data' in message &&
        typeof message.data_type === 'string' &&
        typeof message.data === 'string' &&
        (!('sessionId' in message) || typeof message.sessionId === 'string')
      );

    case 'echo':
      return 'message' in message;

    case 'broadcast':
      return (
        'message' in message &&
        (!('from' in message) || typeof message.from === 'string')
      );

    case 'error':
    case 'success':
      return 'message' in message && typeof message.message === 'string';

    case 'ping':
      return true; // No additional fields required

    default:
      // Allow unknown message types but require basic structure
      return true;
  }
}
```

### Type-Specific Parser Functions

```typescript
export function parseCommandMessage(message: GameMessage): CommandMessage | null {
  return isCommandMessage(message) ? message : null;
}

export function parseGameDataMessage(message: GameMessage): GameDataMessage | null {
  return isGameDataMessage(message) ? message : null;
}

export function parseChatMessage(message: GameMessage): ChatMessage | null {
  return isChatMessage(message) ? message : null;
}

export function parseConnectionMessage(message: GameMessage): ConnectionMessage | null {
  if (message.type !== 'connection') return null;

  const msg = message;
  if (
    !('id' in msg) ||
    !('message' in msg) ||
    typeof msg.id !== 'string' ||
    typeof msg.message !== 'string'
  ) {
    return null;
  }

  return message as ConnectionMessage;
}
```

### Tile Size Validation Parser

```typescript
export function parseTileSizeValidationMessage(
  message: TileSizeValidationMessage
): {
  validation: TileSizeValidation;
  message: TileSizeValidationMessage | null;
} {
  // Validate tile size
  const validation = validateTileSize(message.tileSize);

  return {
    validation,
    message: validation.valid ? message : null,
  };
}
```

## Message Router Implementation (`messageRouter.ts`)

### Main Routing Function

```typescript
export function receiveAndRouteMessage(
  data: WebSocket.Data,
  clientType: ClientType,
  clientId: string,
  handlers: MessageHandlers
): RoutingResult {
  const message = receiveMessage(data, clientType);

  if (!message) {
    const error = `Failed to parse message from client ${clientId}`;
    console.error(error);
    return {
      success: false,
      messageType: 'unknown',
      handlerCalled: null,
      error,
    };
  }

  console.log(`Routing ${message.type} message from ${clientId}`);

  // Route to appropriate handler based on message type
  switch (message.type) {
    case 'tile_size_validation':
      const tileSizeValidation = parseTileSizeValidationMessage(message);
      if (handlers.onTileSizeValidation)
        handlers.onTileSizeValidation(
          tileSizeValidation.message,
          tileSizeValidation.validation,
          clientId
        );
      return {
        success: true,
        handlerCalled: 'onTileSizeValidation',
        messageType: message.type,
      };

    case 'command': {
      const commandMsg = parseCommandMessage(message);
      if (commandMsg && handlers.onCommand) {
        handlers.onCommand(commandMsg, clientId);
        return {
          success: true,
          messageType: message.type,
          handlerCalled: 'onCommand',
        };
      }
      break;
    }

    case 'game_data_message': {
      const gameDataMsg = parseGameDataMessage(message);
      if (gameDataMsg && handlers.onGameData) {
        handlers.onGameData(gameDataMsg, clientId);
        return {
          success: true,
          messageType: message.type,
          handlerCalled: 'onGameData',
        };
      }
      break;
    }

    case 'chat_message': {
      const chatMsg = parseChatMessage(message);
      if (chatMsg && handlers.onChat) {
        handlers.onChat(chatMsg, clientId);
        return {
          success: true,
          messageType: message.type,
          handlerCalled: 'onChat',
        };
      }
      break;
    }

    case 'connection': {
      const connectionMsg = parseConnectionMessage(message);
      if (connectionMsg && handlers.onConnection) {
        handlers.onConnection(connectionMsg, clientId);
        return {
          success: true,
          messageType: message.type,
          handlerCalled: 'onConnection',
        };
      }
      break;
    }

    // Additional cases for other message types...

    default: {
      console.log(`Unknown message type: ${message.type}`);
      if (handlers.onUnknown) {
        handlers.onUnknown(message, clientId);
        return {
          success: true,
          messageType: message.type,
          handlerCalled: 'onUnknown',
        };
      }
      return {
        success: false,
        messageType: message.type,
        handlerCalled: null,
        error: `Unknown message type: ${message.type}`,
      };
    }
  }

  const error = `No handler found for ${message.type} message from ${clientId}`;
  console.error(error);
  return {
    success: false,
    messageType: message.type,
    handlerCalled: null,
    error,
  };
}
```

### Routing Result Interface

```typescript
export interface RoutingResult {
  success: boolean;
  messageType: string;
  handlerCalled: string | null;
  error?: string;
}
```

## Message Handler Implementations (`helperFunctions.ts`)

### Game Data Handler

```typescript
export function handleGameData(gameMessage: GameDataMessage, clientId: string): void {
  const client = clients.get(clientId);
  if (!client?.gameSessionId) {
    console.warn(`Client ${clientId} rejected - not in session`);
    return;
  }

  // ONLY accept player_action from clients
  if (gameMessage.data_type !== 'player_action') {
    console.warn(`Client ${clientId} sent unauthorized ${gameMessage.data_type} - rejected`);
    return;
  }

  const session = gameSessions.get(client.gameSessionId);
  if (!session) {
    console.error(`Session ${client.gameSessionId} not found for client ${clientId}`);
    return;
  }

  // Only process actions during active gameplay
  if (session.game.getGamePhase() !== 'playing') {
    console.log(`Ignoring action - game phase is ${session.game.getGamePhase()}`);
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
      // Update session activity timestamp
      session.lastUpdate = Date.now();
      console.log(`Player ${client.playerId} changed direction to ${newDirection}`);
    } else {
      console.warn(`Invalid direction ${newDirection} from player ${client.playerId}`);
    }
  } else {
    console.warn(`Invalid action format from client ${clientId}: ${actionData}`);
  }
}
```

### Chat Message Handler

```typescript
export function handleChatMessage(chatMessage: ChatMessage, clientId: string): void {
  console.log(`CHAT MESSAGE from ${clientId}: ${chatMessage.message}`);

  // Get sender info
  const senderClient = clients.get(clientId);
  const senderType = senderClient?.type || 'unknown';
  const senderPlayerId = senderClient?.playerId;
  const senderSessionId = senderClient?.gameSessionId;

  // 1. Send chat acknowledgment back to sender
  if (senderClient && senderClient.ws.readyState === WebSocket.OPEN) {
    const chatAck: ChatMessage = {
      type: 'chat_message',
      message: `Server received your message: "${chatMessage.message}"`,
      timestamp: Date.now(),
    };

    console.log(`Sending chat acknowledgment to ${clientId}`);
    sendMessage(senderClient.ws, chatAck, senderClient.type);
  }

  // 2. Broadcast chat to session members first (if in a session)
  let sessionBroadcastCount = 0;
  if (senderSessionId) {
    const session = gameSessions.get(senderSessionId);
    if (session) {
      const sessionChatMessage: ChatMessage = {
        type: 'chat_message',
        message: `[P${senderPlayerId}] ${chatMessage.message}`,
        timestamp: Date.now(),
      };

      session.players.forEach((player, playerId) => {
        if (playerId !== senderPlayerId && player.ws.readyState === WebSocket.OPEN) {
          console.log(`Broadcasting chat to session member P${playerId}`);
          sendMessage(player.ws, sessionChatMessage, player.type);
          sessionBroadcastCount++;
        }
      });
    }
  }

  // 3. Broadcast to all other connected clients (global chat)
  const globalChatMessage: ChatMessage = {
    type: 'chat_message',
    message: `[${senderType.toUpperCase()}${senderPlayerId ? `-P${senderPlayerId}` : ''}] ${chatMessage.message}`,
    timestamp: Date.now(),
  };

  let globalBroadcastCount = 0;
  clients.forEach((client, id) => {
    if (id !== clientId && client.ws.readyState === WebSocket.OPEN) {
      // Skip session members if already sent to them
      if (senderSessionId && client.gameSessionId === senderSessionId) {
        return;
      }

      console.log(`Broadcasting chat to ${id} (${client.type})`);
      sendMessage(client.ws, globalChatMessage, client.type);
      globalBroadcastCount++;
    }
  });

  console.log(`Chat broadcasted to ${sessionBroadcastCount} session members and ${globalBroadcastCount} other clients`);

  // 4. For testing with single client, send auto-reply
  if (sessionBroadcastCount + globalBroadcastCount <= 1) {
    console.log(`Auto-reply mode for single client`);

    setTimeout(() => {
      if (senderClient && senderClient.ws.readyState === WebSocket.OPEN) {
        const autoReply: ChatMessage = {
          type: 'chat_message',
          message: `Server auto-reply: Thanks for your message "${chatMessage.message}"! You are Player ${senderPlayerId || 'Unknown'} in session ${senderSessionId || 'None'}`,
          timestamp: Date.now(),
        };

        sendMessage(senderClient.ws, autoReply, senderClient.type);
        console.log(`Sent auto-reply to ${clientId}`);
      }
    }, 2000);
  }
}
```

## Validation Implementation (`connectionTypes.ts`)

### Tile Size Validation

```typescript
export function validateTileSize(tileSize: number): TileSizeValidation {
  const valid = Number.isInteger(tileSize) && tileSize > 0 && tileSize % TILE_SIZE_BASE === 0;
  
  return {
    valid,
    reason: !valid ? `Tile size must be positive integer multiple of ${TILE_SIZE_BASE}` : undefined
  };
}
```

### Type Guards

```typescript
export function isCommandMessage(message: GameMessage): message is CommandMessage {
  return message.type === 'command';
}

export function isGameDataMessage(message: GameMessage): message is GameDataMessage {
  return message.type === 'game_data_message';
}

export function isChatMessage(message: GameMessage): message is ChatMessage {
  return message.type === 'chat_message';
}

export function isErrorMessage(message: GameMessage): message is ErrorMessage {
  return message.type === 'error';
}
```

## Utility Functions Implementation

### WebSocket Data Normalization

```typescript
export function normalizeWebSocketData(data: WebSocket.Data): string | Buffer {
  if (typeof data === 'string') {
    return data;
  } else if (Buffer.isBuffer(data)) {
    return data;
  } else if (data instanceof ArrayBuffer) {
    return Buffer.from(data);
  } else if (Array.isArray(data)) {
    // Handle array of Buffer (fragmented messages)
    return Buffer.concat(data);
  } else {
    console.error('Unexpected WebSocket data type:', typeof data);
    return Buffer.alloc(0);
  }
}
```

### Type Assertion Helper

```typescript
export function assertGameMessageType<T extends GameMessage>(
  message: GameMessage,
  validator: (msg: GameMessage) => msg is T
): T | null {
  return validator(message) ? message : null;
}
```

## Broadcasting Implementation (`helperFunctions.ts`)

### Global Broadcast Function

```typescript
export function broadcastToAll(message: GameMessage, excludeClientId?: string) {
  let broadcastCount = 0;

  clients.forEach((client, clientId) => {
    if (excludeClientId && clientId === excludeClientId) return;

    if (client.ws.readyState === WebSocket.OPEN) {
      sendMessage(client.ws, message, client.type);
      broadcastCount++;
    }
  });

  console.log(`Broadcasted ${message.type} message to ${broadcastCount} clients`);
}
```

### Session Input Broadcasting

```typescript
export function broadcastInputToSession(
  session: GameSession,
  playerId: number,
  direction: number,
  sequence: number
): void {
  // Just the input and sequence
  const inputMessage: GameDataMessage = {
    type: 'game_data_message',
    data_type: 'player_action',
    data: `playerId:${playerId},direction:${direction}`,
    metadata: `seq:${sequence}`,
    sessionId: session.id,
    timestamp: Date.now(),
  };

  session.players.forEach((player) => {
    sendMessage(player.ws, inputMessage, player.type);
  });
}
```

This implementation documentation reflects exactly what's written in your code for the communication protocol module.