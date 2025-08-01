# Snake Game Implementation

This document details the actual implementation of the Snake game for the multiplayer arcade backend, covering the specific code for game mechanics, player management, and Snake-specific logic.

## Game Configuration Implementation

### Initial Configuration Constants

```typescript
export const initialSnakeGameConfig = {
  boardWidth: BOARD_WIDTH,
  boardHeight: BOARD_HEIGHT,
  gameSpeed: BASE_SPEED,
  maxPlayers: MAX_PLAYERS_IN_SESSION,
  targetScore: TARGET_SCORE,
};
```

### Constructor Implementation

```typescript
constructor(
  config: Partial<GameConfig> = {},
  eventCallback?: (event: string, data: Record<string, unknown>) => void
) {
  this.config = {
    ...initialSnakeGameConfig,
    ...config,
  };

  this.eventCallback = eventCallback;

  // Initialize gameState - all coordinates in 8-pixel units
  this.gameState = {
    players: new Map(),
    food: { x: 0, y: 0 },
    scores: {},
    gamePhase: 'waiting',
    targetScore: this.config.targetScore,
  };

  // Generate food in 8-pixel grid coordinates
  this.gameState.food = this.generateFood();

  console.log(
    `AuthoritativeSnakeGame initialized: ${this.config.boardWidth}x${this.config.boardHeight} tiles (8px units)`
  );
}
```

## Player Management Implementation

### Add Player Function

```typescript
addPlayer(clientId: string, playerId: number): { success: boolean; playerId?: number } {
  if (this.gameState.players.size >= this.config.maxPlayers) {
    return { success: false };
  }

  // Diagonal starting positions with maximum separation
  const startPositions = {
    1: {
      x: 2,
      y: 2,
      direction: DIR_RIGHT, // Move away from opponent
      length: 1,
    },
    2: {
      x: 37,
      y: 27,
      direction: DIR_LEFT, // Move away from opponent
      length: 1,
    },
  };

  const position = startPositions[playerId as 1 | 2];
  if (!position) {
    return { success: false };
  }

  console.log(
    `Adding Player ${playerId} at grid position (${position.x}, ${position.y}) facing direction ${position.direction}`
  );

  this.gameState.players.set(clientId, {
    id: clientId,
    playerId,
    x: position.x,
    y: position.y,
    direction: position.direction,
    length: position.length,
    body: [
      { x: position.x, y: position.y }, // Just the head initially
    ],
    alive: true,
    lastInputTime: Date.now(),
  });

  this.gameState.scores[playerId] = 0;

  console.log(`Player ${playerId} separation: ${this.calculatePlayerSeparation()} tiles`);

  return { success: true, playerId };
}
```

### Remove Player Function

```typescript
removePlayer(clientId: string): void {
  const player = this.gameState.players.get(clientId);
  if (!player) return;

  const playerId = player.playerId;
  this.gameState.players.delete(clientId);
  delete this.gameState.scores[playerId];

  console.log(`Player ${playerId} removed from game`);

  if (this.gameState.gamePhase === 'playing') {
    this.endGame();
  }
}
```

### Player Separation Calculation

```typescript
private calculatePlayerSeparation(): number {
  const players = Array.from(this.gameState.players.values());
  if (players.length < 2) return 0;

  const p1 = players.find((p) => p.playerId === 1);
  const p2 = players.find((p) => p.playerId === 2);

  if (!p1 || !p2) return 0;

  const dx = p2.x - p1.x;
  const dy = p2.y - p1.y;
  return Math.sqrt(dx * dx + dy * dy);
}
```

## Input Processing Implementation

### Process Player Input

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

  console.log(`Player ${player.playerId} changed direction to ${direction}`);

  this.emitEvent('direction_changed', {
    playerId: player.playerId,
    direction,
    sequence: this.inputSequence,
  });

  return true;
}
```

## Game Loop Implementation

### Game Start Function

```typescript
startGame(): void {
  if (this.gameState.gamePhase !== 'waiting') return;

  this.gameState.gamePhase = 'playing';
  this.tickCounter = 0;
  this.gameSpeed = 250; // Reset to slower start speed

  console.log(`Snake game started with ${this.gameState.players.size} players`);
  console.log(`Initial separation: ${this.calculatePlayerSeparation().toFixed(1)} tiles`);
}
```

### Main Game Loop

```typescript
private gameLoop(): void {
  for (const [clientId, player] of this.gameState.players) {
    if (!player.alive) continue;

    this.movePlayer(player);
    this.checkCollisions(player, clientId);
  }

  // Check win conditions
  const alivePlayers = Array.from(this.gameState.players.values()).filter(
    (p) => p.alive
  );
  const hasScoreWinner = Object.values(this.gameState.scores).some(
    (score) => score >= this.gameState.targetScore
  );

  if (alivePlayers.length <= 1 || hasScoreWinner) {
    const winner =
      alivePlayers.length === 1
        ? alivePlayers[0].playerId
        : Object.entries(this.gameState.scores).reduce((a, b) =>
            a[1] > b[1] ? a : b
          )[0];
    console.log(`Game ending - Winner: Player ${winner}`);
    this.endGame();
    return;
  }
}
```

### Tick Function

```typescript
tick(): void {
  if (this.gameState.gamePhase === 'playing') {
    this.gameLoop();
  }
}
```

## Movement Implementation

### Move Player Function

```typescript
private movePlayer(player: PlayerSnakeState): void {
  const oldX = player.x;
  const oldY = player.y;
  const oldDirection = player.direction;

  // Move by 1 grid unit
  switch (player.direction) {
    case DIR_UP:
      player.y--;
      break;
    case DIR_RIGHT:
      player.x++;
      break;
    case DIR_DOWN:
      player.y++;
      break;
    case DIR_LEFT:
      player.x--;
      break;
  }

  // Handle wrapping IMMEDIATELY after movement
  let wrappedX = false;
  let wrappedY = false;

  if (player.x < 0) {
    console.log(
      `[SERVER] Player ${player.playerId} wrapped LEFT: ${player.x} → ${this.config.boardWidth - 1}`
    );
    player.x = this.config.boardWidth - 1;
    wrappedX = true;
  } else if (player.x >= this.config.boardWidth) {
    console.log(
      `[SERVER] Player ${player.playerId} wrapped RIGHT: ${player.x} → 0`
    );
    player.x = 0;
    wrappedX = true;
  }

  if (player.y < 0) {
    console.log(
      `[SERVER] Player ${player.playerId} wrapped UP: ${player.y} → ${this.config.boardHeight - 1}`
    );
    player.y = this.config.boardHeight - 1;
    wrappedY = true;
  } else if (player.y >= this.config.boardHeight) {
    console.log(
      `[SERVER] Player ${player.playerId} wrapped DOWN: ${player.y} → 0`
    );
    player.y = 0;
    wrappedY = true;
  }

  // Add new head to body after wrapping is complete
  player.body.unshift({ x: player.x, y: player.y });

  // Remove tail unless we just ate food
  if (player.body.length > player.length) {
    player.body.pop();
  }

  // Calculate jump correctly for wrapped movement
  let jumpX, jumpY;
  if (wrappedX) {
    jumpX = 1; // Wrapping is logically a 1-tile move
  } else {
    jumpX = Math.abs(player.x - oldX);
  }

  if (wrappedY) {
    jumpY = 1; // Wrapping is logically a 1-tile move
  } else {
    jumpY = Math.abs(player.y - oldY);
  }

  // Only flag as bug if it's NOT a wrapping move
  if ((jumpX > 1 || jumpY > 1) && !wrappedX && !wrappedY) {
    console.error(
      `SERVER BUG: Player ${player.playerId} jumped ${jumpX},${jumpY} tiles!`
    );
    console.error(
      `  Movement: (${oldX}, ${oldY}) → (${player.x}, ${player.y}), direction=${oldDirection}`
    );
    console.error(
      `  Board size: ${this.config.boardWidth} x ${this.config.boardHeight}`
    );
  }
}
```

## Collision Detection Implementation

### Check Collisions Function

```typescript
private checkCollisions(player: PlayerSnakeState, clientId: string): void {
  // Self collision (only check if snake is longer than 1)
  if (player.length > 1) {
    for (let i = 1; i < player.body.length; i++) {
      if (player.x === player.body[i].x && player.y === player.body[i].y) {
        player.alive = false;
        console.log(
          `Player ${player.playerId} self collision at (${player.x}, ${player.y})`
        );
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
        console.log(
          `Player ${player.playerId} hit Player ${otherPlayer.playerId} at (${player.x}, ${player.y})`
        );
        this.emitEvent('collision', {
          playerId: player.playerId,
          cause: 'opponent',
        });
        return;
      }
    }
  }

  // Food collision
  if (
    player.x === this.gameState.food.x &&
    player.y === this.gameState.food.y
  ) {
    player.length++;
    this.gameState.scores[player.playerId]++;
    const oldFood = { ...this.gameState.food };
    this.gameState.food = this.generateFood();

    console.log(
      `Player ${player.playerId} ate food at (${oldFood.x}, ${oldFood.y}), grew to length ${player.length}, new food at (${this.gameState.food.x}, ${this.gameState.food.y})`
    );

    this.emitEvent('food_eaten', {
      playerId: player.playerId,
      newFoodX: this.gameState.food.x,
      newFoodY: this.gameState.food.y,
    });
  }
}
```

## Food Generation Implementation

### Generate Food Function

```typescript
private generateFood(): { x: number; y: number } {
  let food;
  let attempts = 0;

  do {
    // Generate food in grid coordinates (8-pixel units)
    food = {
      x: Math.floor(Math.random() * this.config.boardWidth),
      y: Math.floor(Math.random() * this.config.boardHeight),
    };
    attempts++;
  } while (this.isFoodOnSnake(food) && attempts < 100);

  // If we can't find a spot after 100 attempts, just use the last generated position
  if (attempts >= 100) {
    console.warn('Could not find empty spot for food after 100 attempts');
  }

  return food;
}
```

### Food Validation Function

```typescript
private isFoodOnSnake(food: { x: number; y: number }): boolean {
  for (const player of this.gameState.players.values()) {
    for (const segment of player.body) {
      if (food.x === segment.x && food.y === segment.y) {
        return true;
      }
    }
  }
  return false;
}
```

## State Management Implementation

### Format Game State Data

```typescript
formatGameStateData(): string {
  const players = Array.from(this.gameState.players.entries());
  const p1Entry = players.find(
    ([_clientId, player]) => player.playerId === 1
  );
  const p2Entry = players.find(
    ([_clientId, player]) => player.playerId === 2
  );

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

### State Access Functions

```typescript
getGameState(): SnakeGameState {
  return { ...this.gameState };
}

getGamePhase(): SnakeGameState['gamePhase'] {
  return this.gameState.gamePhase;
}

getPlayerCount(): number {
  return this.gameState.players.size;
}

isGameActive(): boolean {
  return this.gameState.gamePhase === 'playing';
}

getTargetScore(): number {
  return this.config.targetScore;
}
```

## Event System Implementation

### Emit Event Function

```typescript
private emitEvent(event: string, data: Record<string, unknown>): void {
  if (this.eventCallback) {
    this.eventCallback(event, data);
  }
}
```

### End Game Function

```typescript
private endGame(): void {
  this.gameState.gamePhase = 'ended';
  console.log('Snake game ended');
}

forceEndGame(): void {
  this.endGame();
}
```

## Snake Game Factory Implementation (`gameSessionFactories.ts`)

### Snake Session Creation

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

## Snake Game State Interface

### Player Snake State

```typescript
interface PlayerSnakeState {
  id: string;           // Client ID
  playerId: number;     // Player number (1 or 2)
  x: number;            // Current head X position
  y: number;            // Current head Y position
  direction: number;    // Current movement direction
  length: number;       // Current snake length
  body: Array<{ x: number; y: number }>; // All body segments
  alive: boolean;       // Player alive status
  lastInputTime: number; // Last input timestamp for rate limiting
}
```

### Snake Game State

```typescript
interface SnakeGameState extends BaseGameState {
  players: Map<string, PlayerSnakeState>;  // Players by client ID
  food: { x: number; y: number };          // Current food position
  scores: Record<number, number>;          // Scores by player ID
  gamePhase: 'waiting' | 'playing' | 'ended';
  targetScore: number;                     // Win condition score
}
```

## Direction Constants Implementation

### Direction Values

```typescript
const DIR_RIGHT = 1;
const DIR_DOWN = 2;
const DIR_LEFT = 3;
const DIR_UP = 4;
```

### Direction Opposites Map

```typescript
const SNAKE_GAME_OPPOSITES = {
  [DIR_RIGHT]: DIR_LEFT,
  [DIR_LEFT]: DIR_RIGHT,
  [DIR_UP]: DIR_DOWN,
  [DIR_DOWN]: DIR_UP,
};
```

This implementation documentation reflects exactly what's written in your code for the Snake game specific logic and mechanics.