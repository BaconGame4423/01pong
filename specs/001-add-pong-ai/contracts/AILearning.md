# Module Contract: AILearning

**Module**: AILearning
**Version**: 1.0.0
**Purpose**: Tracks player behavior patterns, makes predictions, and adapts AI difficulty

## Interface

### Public Methods

#### `recordAction(action: PlayerAction): void`

**Description**: Records a player action for pattern learning

**Parameters**:
```typescript
type PlayerAction = {
  type: 'movement' | 'shot' | 'hit';
  timestamp: number;
  data: {
    position?: { x: number, y: number };
    angle?: number;
    hitPosition?: number; // 0 (top) to 1 (bottom)
    reactionTime?: number;
  };
}
```

**Returns**: void

**Side Effects**:
- Updates pattern statistics
- May trigger pattern training
- Increases training iteration count

**Preconditions**:
- Game must be in progress
- action must be valid

**Postconditions**:
- Pattern data updated
- AI parameters may be adjusted

---

#### `predictMove(gameState: GameState): AIPaddleMove`

**Description**: Predicts optimal AI paddle position based on learned patterns

**Parameters**:
- `gameState: GameState` - Current game state

**Returns**:
```typescript
type AIPaddleMove = {
  targetY: number;
  confidence: number; // 0.0 - 1.0
  reactionDelay: number; // milliseconds
  strategy: 'physics' | 'pattern' | 'hybrid';
}
```

**Side Effects**:
- May trigger pattern adaptation
- Records prediction for training validation

**Preconditions**:
- Learning data must be loaded
- Ball must be on player's side approaching

**Postconditions**:
- AI paddle move calculated
- Confidence reflects prediction quality

---

#### `adapt(gameSummary: GameSummary): void`

**Description**: Adapts AI difficulty parameters based on game outcome

**Parameters**:
```typescript
type GameSummary = {
  playerScore: number;
  aiScore: number;
  winner: 'player' | 'ai';
  duration: number;
  rallyCount: number;
  patternsUsed: string[];
}
```

**Returns**: void

**Side Effects**:
- Updates AI parameters (reactionSpeed, predictionAccuracy, errorRate)
- May increase or decrease difficulty
- Triggers pattern pruning if needed

**Preconditions**:
- Game must be complete
- gameSummary must have valid scores

**Postconditions**:
- AI difficulty adjusted
- Learning data persisted (via Storage module)

---

#### `getDifficulty(): DifficultyInfo`

**Description**: Returns current AI difficulty information

**Parameters**: None

**Returns**:
```typescript
type DifficultyInfo = {
  level: number; // 0.0 - 1.0
  label: 'Beginner' | 'Intermediate' | 'Advanced' | 'Expert' | 'Master';
  gamesPlayed: number;
  parameters: {
    reactionSpeed: number; // 0.0 - 1.0
    predictionAccuracy: number; // 0.0 - 1.0
    errorRate: number; // 0.0 - 1.0
  };
}
```

**Side Effects**: None

**Preconditions**: None

**Postconditions**: Returns current difficulty state

---

#### `reset(): void`

**Description**: Resets AI to beginner level (clears learning data)

**Parameters**: None

**Returns**: void

**Side Effects**:
- Clears all pattern data
- Resets AI parameters to defaults
- Clears recent games history

**Preconditions**: None

**Postconditions**:
- AI returns to beginner state
- Learning data cleared

---

### Data Management

#### `load(data: LearningData): boolean`

**Description**: Loads learning data from storage

**Parameters**:
- `data: LearningData` - Learning data object

**Returns**: boolean - True if successful, false if invalid data

**Side Effects**:
- Replaces current learning data
- Runs migrations if version mismatch

**Preconditions**:
- data must have valid schema
- data.version must be supported

**Postconditions**:
- Learning data loaded and ready

---

#### `save(): LearningData`

**Description**: Returns current learning data for persistence

**Parameters**: None

**Returns**: `LearningData` - Current learning state

**Side Effects**: None

**Preconditions**: None

**Postconditions**: Returns data ready for localStorage

---

## Internal Algorithms

### Pattern Weighting

Weights are dynamically adjusted based on data confidence:

```javascript
if (totalShots < 5) {
  weights = { position: 0.2, angle: 0.6, timing: 0.1, hit: 0.1 };
} else if (totalShots < 20) {
  weights = { position: 0.3, angle: 0.4, timing: 0.2, hit: 0.1 };
} else {
  weights = { position: 0.35, angle: 0.30, timing: 0.20, hit: 0.15 };
}
```

### Difficulty Progression

```javascript
difficultyLevel = Math.log2(gamesPlayed + 1) / Math.log2(21);

// Map to parameters
reactionSpeed = Math.min(0.5 + (difficultyLevel * 0.35), 0.85);
predictionAccuracy = Math.min(0.3 + (difficultyLevel * 0.65), 0.95);
errorRate = Math.max(0.4 - (difficultyLevel * 0.35), 0.05);
```

### Adaptive Adjustment

```javascript
playerWinRate = gamesWon / (gamesWon + gamesLost);

if (playerWinRate > 0.7) {
  // Increase difficulty
  predictionAccuracy = Math.min(0.95, predictionAccuracy + 0.05);
} else if (playerWinRate < 0.3) {
  // Decrease difficulty
  predictionAccuracy = Math.max(0.3, predictionAccuracy - 0.05);
}
```

## Dependencies

- **Storage**: For loading/saving learning data
- **GameEngine**: For game state access (read-only)

## Performance Requirements

- Pattern updates must complete within 1ms
- Predictions must complete within 2ms
- Adaptation must complete within 5ms

## Error Handling

| Error | Handling |
|-------|----------|
| Invalid learning data | Use default values, log warning |
| NaN in calculations | Reset to defaults, log error |
| Storage error | Continue with in-memory data, notify user |

---

**Contract Status**: ✅ Approved for implementation
