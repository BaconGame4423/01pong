# Module Contract: UI

**Module**: UI
**Version**: 1.0.0
**Purpose**: Manages user interface rendering, score display, and game interactions

## Interface

### Public Methods

#### `init(canvas: HTMLCanvasElement): void`

**Description**: Initializes UI with canvas element

**Parameters**:
- `canvas: HTMLCanvasElement` - Canvas DOM element

**Returns**: void

**Side Effects**:
- Sets up canvas context
- Creates UI overlays
- Binds event listeners

**Preconditions**:
- canvas must exist in DOM

**Postconditions**:
- UI initialized and ready

---

#### `updateScore(playerScore: number, aiScore: number): void`

**Description**: Updates score display

**Parameters**:
- `playerScore: number` - Player's current score
- `aiScore: number` - AI's current score

**Returns**: void

**Side Effects**:
- Updates score display text
- May animate score change

**Preconditions**:
- UI must be initialized

**Postconditions**:
- Score display updated

---

#### `showMessage(message: string, duration?: number): void`

**Description**: Displays a temporary message overlay

**Parameters**:
- `message: string` - Message to display
- `duration?: number` - Display duration in ms (default: 2000)

**Returns**: void

**Side Effects**:
- Shows overlay message
- Auto-hides after duration

**Preconditions**:
- UI must be initialized

**Postconditions**:
- Message displayed and auto-hidden

---

#### `showGameOver(winner: 'player' | 'ai', playerScore: number, aiScore: number): void`

**Description**: Displays game over screen

**Parameters**:
- `winner: 'player' | 'ai'` - Who won
- `playerScore: number` - Player's final score
- `aiScore: number` - AI's final score

**Returns**: void

**Side Effects**:
- Shows game over overlay
- Displays winner and scores
- Shows "Play Again" button

**Preconditions**:
- UI must be initialized

**Postconditions**:
- Game over screen visible

---

#### `hideGameOver(): void`

**Description**: Hides game over screen

**Parameters**: None

**Returns**: void

**Side Effects**:
- Removes game over overlay

**Preconditions**: None

**Postconditions**:
- Game over screen hidden

---

#### `showAIThinking(show: boolean): void`

**Description**: Shows/hides AI "thinking" indicator

**Parameters**:
- `show: boolean` - True to show, false to hide

**Returns**: void

**Side Effects**:
- Displays AI thinking animation if show is true

**Preconditions**:
- UI must be initialized

**Postconditions**:
- Thinking indicator state updated

---

#### `updateDifficulty(difficulty: DifficultyInfo): void`

**Description**: Updates AI difficulty display

**Parameters**:
```typescript
type DifficultyInfo = {
  level: number; // 0.0 - 1.0
  label: 'Beginner' | 'Intermediate' | 'Advanced' | 'Expert' | 'Master';
  gamesPlayed: number;
  parameters: {
    reactionSpeed: number;
    predictionAccuracy: number;
    errorRate: number;
  };
}
```

**Returns**: void

**Side Effects**:
- Updates difficulty label display
- May show progress bar

**Preconditions**:
- UI must be initialized

**Postconditions**:
- Difficulty display updated

---

#### `showLearningProgress(patternsLearned: number, totalPatterns: number): void`

**Description**: Displays learning progress indicator

**Parameters**:
- `patternsLearned: number` - Number of patterns learned
- `totalPatterns: number` - Total patterns capacity

**Returns**: void

**Side Effects**:
- Shows learning progress bar
- May show "New patterns learned!" message

**Preconditions**:
- UI must be initialized

**Postconditions**:
- Learning progress displayed

---

#### `showStorageWarning(): void`

**Description**: Displays storage unavailable warning

**Parameters**: None

**Returns**: void

**Side Effects**:
- Shows warning overlay
- Explains that AI learning won't persist

**Preconditions**: None

**Postconditions**:
- Warning displayed

---

#### `hideStorageWarning(): void`

**Description**: Hides storage warning

**Parameters**: None

**Returns**: void

**Side Effects**:
- Removes warning overlay

**Preconditions**: None

**Postconditions**:
- Warning hidden

---

### Event Handling

#### `onKeyPress(event: KeyboardEvent): void`

**Description**: Handles keyboard input events

**Parameters**:
- `event: KeyboardEvent` - Keyboard event

**Returns**: void

**Side Effects**:
- Forwards input to GameEngine
- Prevents default for arrow keys

**Preconditions**:
- GameEngine must be available

**Postconditions**:
- Input processed

---

#### `onPlayAgain(): void`

**Description**: Handles "Play Again" button click

**Parameters**: None

**Returns**: void

**Side Effects**:
- Hides game over screen
- Calls GameEngine.reset()
- Calls GameEngine.start()

**Preconditions**:
- Game must be over
- GameEngine must be available

**Postconditions**:
- New game started

---

## Rendering Methods (Internal)

#### `drawBall(x: number, y: number, radius: number): void`

**Description**: Draws the ball on canvas

**Parameters**:
- `x: number` - Ball X position
- `y: number` - Ball Y position
- `radius: number` - Ball radius

**Returns**: void

**Side Effects**:
- Draws ball on canvas context

---

#### `drawPaddle(x: number, y: number, width: number, height: number, color: string): void`

**Description**: Draws a paddle on canvas

**Parameters**:
- `x: number` - Paddle X position
- `y: number` - Paddle Y position
- `width: number` - Paddle width
- `height: number` - Paddle height
- `color: string` - Paddle color

**Returns**: void

**Side Effects**:
- Draws paddle on canvas context

---

#### `drawScore(playerScore: number, aiScore: number): void`

**Description**: Draws scores on canvas

**Parameters**:
- `playerScore: number` - Player's score
- `aiScore: number` - AI's score

**Returns**: void

**Side Effects**:
- Draws score text on canvas context

---

#### `drawCenterLine(): void`

**Description**: Draws center line on canvas

**Parameters**: None

**Returns**: void

**Side Effects**:
- Draws dashed center line on canvas context

---

#### `clear(): void`

**Description**: Clears the canvas

**Parameters**: None

**Returns**: void

**Side Effects**:
- Clears entire canvas context

---

## DOM Structure

```html
<div id="game-container">
  <canvas id="game-canvas"></canvas>

  <!-- Overlays -->
  <div id="score-overlay">
    <span id="player-score">0</span>
    <span id="ai-score">0</span>
  </div>

  <div id="difficulty-overlay">
    <span id="difficulty-label">Beginner</span>
    <span id="difficulty-bar"></span>
  </div>

  <div id="message-overlay" class="hidden">
    <span id="message-text"></span>
  </div>

  <div id="game-over-overlay" class="hidden">
    <h1 id="winner-text">You Win!</h1>
    <p>Final Score: <span id="final-player-score">0</span> - <span id="final-ai-score">0</span></p>
    <button id="play-again-button">Play Again</button>
  </div>

  <div id="storage-warning-overlay" class="hidden">
    <p>⚠️ Storage Unavailable</p>
    <p>AI learning will not persist between sessions.</p>
    <button id="dismiss-warning">Dismiss</button>
  </div>

  <div id="ai-thinking-indicator" class="hidden">
    <span>AI Thinking...</span>
  </div>
</div>
```

## CSS Classes

| Class | Purpose |
|-------|---------|
| `.hidden` | Hides element (display: none) |
| `.overlay` | Overlay positioning (absolute, centered) |
| `.message` | Message text styling |
| `.button` | Button styling |
| `.thinking` | AI thinking animation |

## Dependencies

- **GameEngine**: For game state and input handling (via events)
- **AILearning**: For difficulty info (read-only)
- **Storage**: For storage warning display

## Performance Requirements

- render() must complete within 10ms
- UI updates must not block game loop
- Overlays must be lightweight DOM operations

## Error Handling

| Error | Handling |
|-------|----------|
| Canvas not found | Throw exception on init |
| Invalid scores | Use 0, log warning |
| DOM operation failure | Continue, log error |

---

**Contract Status**: ✅ Approved for implementation
