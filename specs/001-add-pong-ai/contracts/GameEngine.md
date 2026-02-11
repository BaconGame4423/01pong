# Module Contract: GameEngine

**Module**: GameEngine
**Version**: 1.0.0
**Purpose**: Manages game loop, physics simulation, collision detection, and rendering

## Interface

### Public Methods

#### `start(): void`

**Description**: Starts the game loop, initializing physics and rendering

**Parameters**: None

**Returns**: void

**Side Effects**:
- Initializes game state to "playing"
- Begins requestAnimationFrame loop
- Starts physics updates

**Preconditions**:
- Canvas must be initialized
- Game state must be "idle"

**Postconditions**:
- Game loop is running
- Ball is in motion

---

#### `stop(): void`

**Description**: Stops the game loop

**Parameters**: None

**Returns**: void

**Side Effects**:
- Cancels animation frame requests
- Sets game state to "idle"

**Preconditions**:
- Game loop must be running

**Postconditions**:
- No animation frames are being processed

---

#### `update(dt: number): void`

**Description**: Performs a single physics update step

**Parameters**:
- `dt: number` - Delta time in seconds (fixed timestep: 1/60)

**Returns**: void

**Side Effects**:
- Updates ball position based on velocity
- Detects and resolves collisions
- Updates paddle positions
- Checks for scoring conditions

**Preconditions**:
- Game state must be "playing"
- dt must be positive

**Postconditions**:
- Ball position updated
- Collision state resolved if applicable
- Scores updated if ball passed paddle

---

#### `render(alpha: number): void`

**Description**: Renders the current game state to canvas

**Parameters**:
- `alpha: number` - Interpolation factor (0-1) for smooth rendering

**Returns**: void

**Side Effects**:
- Clears canvas
- Draws paddles, ball, and score
- Interpolates between physics frames

**Preconditions**:
- Canvas must be available
- Game state must be valid

**Postconditions**:
- Canvas displays current game state

---

#### `reset(): void`

**Description**: Resets game to initial state for new game

**Parameters**: None

**Returns**: void

**Side Effects**:
- Resets scores to 0
- Resets ball to center
- Resets paddles to starting positions
- Sets game state to "idle"

**Preconditions**:
- None

**Postconditions**:
- Game ready to start
- All state variables reset

---

#### `handleInput(key: string, pressed: boolean): void`

**Description**: Processes keyboard input for player paddle

**Parameters**:
- `key: string` - Key identifier (e.g., "ArrowUp", "ArrowDown")
- `pressed: boolean` - True for key down, false for key up

**Returns**: void

**Side Effects**:
- Updates paddle velocity based on input

**Preconditions**:
- Game state must be "playing" or "idle"

**Postconditions**:
- Player paddle velocity updated

---

### Events

#### `onScore(side: 'player' | 'ai')`

**Description**: Fired when a point is scored

**Parameters**:
- `side: 'player' | 'ai'` - Which side scored

**Usage**: UI module subscribes to update score display

---

#### `onGameOver(winner: 'player' | 'ai')`

**Description**: Fired when game ends (winning score reached)

**Parameters**:
- `winner: 'player' | 'ai'` - Who won the game

**Usage**: UI module subscribes to show end game screen

---

## Dependencies

- **Canvas API**: For rendering
- **AILearning**: For AI paddle movement decisions
- **UI**: For score display and game over screens (via events)

## Performance Requirements

- Must maintain 30+ FPS
- Physics update must complete within 5ms
- Render must complete within 10ms

## Error Handling

| Error | Handling |
|-------|----------|
| Canvas not available | Throw exception on init |
| Invalid dt | Clamp to fixed timestep |
| NaN in physics state | Reset ball to center, log warning |

---

**Contract Status**: ✅ Approved for implementation
