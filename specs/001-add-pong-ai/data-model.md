# Data Model: Browser Pong Game with Learning AI

**Branch**: `001-add-pong-ai`
**Date**: 2026-02-11
**Phase**: Phase 1 - Design & Contracts

## Entity Overview

This data model defines the core entities and their relationships for the Pong game system. The system manages game state, AI learning data, and player profiles in a browser-based, single-file application.

---

## Entity: LearningData

**Purpose**: Represents the AI's accumulated knowledge about player behavior patterns and adaptation parameters. This data persists across game sessions to enable progressive AI improvement.

### Fields

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `version` | number | Schema version for data migration | Required, integer > 0 |
| `metadata.lastSaved` | timestamp | ISO 8601 timestamp of last save | Required |
| `metadata.totalGamesPlayed` | number | Total games played by player | Required, integer >= 0 |
| `player.highScore` | number | Player's highest score achieved | Required, integer >= 0 |
| `player.totalScore` | number | Cumulative score across all games | Required, integer >= 0 |
| `player.gamesWon` | number | Games player has won | Required, integer >= 0 |
| `aiLearning.modelVersion` | string | AI model identifier | Required, format: "v[0-9]+" |
| `aiLearning.lastTrained` | timestamp | Last time AI learning updated | Required |
| `aiLearning.totalTrainingIterations` | number | Number of learning updates | Required, integer >= 0 |
| `aiLearning.patterns` | Pattern[] | Array of learned patterns | Required, max 50 patterns |
| `aiLearning.recentGames` | GameSummary[] | Summary of last 50 games | Required, max 50 entries |

### Relationships

- LearningData **contains** Pattern[] (1-to-many)
- LearningData **contains** GameSummary[] (1-to-many)

### State Transitions

```
[Initial State]
  ↓ (First game played)
[Collecting Data] - patterns accumulating
  ↓ (After 5+ games)
[Learning Active] - pattern-based predictions enabled
  ↓ (After 20+ games)
[Expert Mode] - maximum AI performance reached
```

### Validation Rules

- `totalGamesPlayed` must equal `player.gamesWon + player.gamesLost` (if gamesLost tracked)
- `patterns.length` must not exceed 50 (LRU eviction when exceeded)
- `recentGames.length` must not exceed 50
- All timestamps must be valid ISO 8601 strings

---

## Entity: Pattern

**Purpose**: Represents a specific player behavior pattern that the AI has learned and can use for predictions.

### Fields

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `type` | string | Pattern type identifier | Required, enum: "movement", "reaction", "angle", "hitPosition" |
| `frequency` | number | How often pattern occurs (0.0 - 1.0) | Required, range [0, 1] |
| `confidence` | number | Statistical confidence level (0.0 - 1.0) | Required, range [0, 1] |
| `data` | object | Pattern-specific data | Required, varies by type |
| `lastSeen` | timestamp | When this pattern was last observed | Required |

### Pattern Data Variants

**Type: "movement"**
```javascript
{
  type: "movement",
  frequency: 0.8,
  confidence: 0.9,
  data: {
    preferredZones: [0, 1, 2], // Zones where player aims most
    zoneCounts: [10, 15, 5, 2, 1, 0, 0, 0, 1, 3] // Per-zone hit counts
  },
  lastSeen: "2026-02-11T07:00:00Z"
}
```

**Type: "reaction"**
```javascript
{
  type: "reaction",
  frequency: 0.6,
  confidence: 0.85,
  data: {
    avgReactionTime: 250, // milliseconds
    earlyMoves: 0.3, // proportion of early moves
    lateMoves: 0.2
  },
  lastSeen: "2026-02-11T07:00:00Z"
}
```

**Type: "angle"**
```javascript
{
  type: "angle",
  frequency: 0.5,
  confidence: 0.8,
  data: {
    flatShots: 10,
    steepUp: 5,
    steepDown: 3,
    meanAngle: 0.15,
    variance: 0.05
  },
  lastSeen: "2026-02-11T07:00:00Z"
}
```

**Type: "hitPosition"**
```javascript
{
  type: "hitPosition",
  frequency: 0.7,
  confidence: 0.85,
  data: {
    top: 8,
    middle: 12,
    bottom: 5
  },
  lastSeen: "2026-02-11T07:00:00Z"
}
```

### Validation Rules

- `frequency` + `confidence` must be updated incrementally
- `lastSeen` must be current timestamp when pattern is observed
- Pattern is evicted if not seen in last 20 games

---

## Entity: GameSummary

**Purpose**: Lightweight summary of a completed game for training and analytics.

### Fields

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `gameId` | string | Unique game identifier | Required |
| `timestamp` | timestamp | When game completed | Required |
| `playerScore` | number | Player's final score | Required, integer >= 0 |
| `aiScore` | number | AI's final score | Required, integer >= 0 |
| `winner` | string | Who won the game | Required, enum: "player", "ai", "draw" |
| `duration` | number | Game duration in seconds | Required, integer > 0 |
| `rallyCount` | number | Total number of rallies | Required, integer >= 0 |
| `patterns` | string[] | Pattern IDs used in this game | Optional |

---

## Entity: GameState

**Purpose**: Runtime state of the current game session. Not persisted to localStorage (recreated each game).

### Fields

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `status` | string | Current game status | Required, enum: "idle", "playing", "paused", "ended" |
| `ball` | Ball | Ball state object | Required |
| `playerPaddle` | Paddle | Player paddle state | Required |
| `aiPaddle` | Paddle | AI paddle state | Required |
| `playerScore` | number | Player's current score | Required, integer >= 0 |
| `aiScore` | number | AI's current score | Required, integer >= 0 |
| `winningScore` | number | Score to win game | Required, integer > 0, default 5 |
| `currentRally` | number | Length of current rally | Required, integer >= 0 |

### State Transitions

```
[idle] --(start game)--> [playing]
[playing] --(pause)--> [paused]
[paused] --(resume)--> [playing]
[playing] --(score reaches winning)--> [ended]
[ended] --(play again)--> [idle]
```

---

## Entity: Ball

**Purpose**: Represents ball position, velocity, and physical properties.

### Fields

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `x` | number | X position (pixels) | Required, range [0, canvasWidth] |
| `y` | number | Y position (pixels) | Required, range [0, canvasHeight] |
| `vx` | number | X velocity (pixels/second) | Required |
| `vy` | number | Y velocity (pixels/second) | Required |
| `speed` | number | Current speed magnitude | Required, range [100, 800] |
| `radius` | number | Ball radius in pixels | Required, integer > 0, default 8 |

### Default Values

```javascript
{
  x: canvasWidth / 2,
  y: canvasHeight / 2,
  vx: 0,
  vy: 0,
  speed: 400,
  radius: 8
}
```

---

## Entity: Paddle

**Purpose**: Represents a player or AI paddle.

### Fields

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `x` | number | X position (pixels) | Required |
| `y` | number | Y position (pixels) | Required, range [0, canvasHeight - height] |
| `width` | number | Paddle width in pixels | Required, integer > 0 |
| `height` | number | Paddle height in pixels | Required, integer > 0 |
| `speed` | number | Maximum movement speed (pixels/second) | Required, > 0 |

### Default Values (Player Paddle)
```javascript
{
  x: 50,
  y: canvasHeight / 2 - 40,
  width: 15,
  height: 80,
  speed: 500
}
```

### Default Values (AI Paddle)
```javascript
{
  x: canvasWidth - 65,
  y: canvasHeight / 2 - 40,
  width: 15,
  height: 80,
  speed: 400  // Slightly slower than player
}
```

---

## Entity: PlayerProfile

**Purpose**: Aggregates player-specific metrics and learning data for personalized AI adaptation.

### Fields

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `profileId` | string | Unique profile identifier | Required |
| `created` | timestamp | Profile creation time | Required |
| `lastPlayed` | timestamp | Last game played | Required |
| `winRate` | number | Player's win rate (0.0 - 1.0) | Required, range [0, 1] |
| `avgRallyLength` | number | Average rally length | Required, number > 0 |
| `skillLevel` | string | Estimated skill category | Optional, enum: "beginner", "intermediate", "advanced", "expert" |
| `movementPatterns` | PatternData | Movement behavior data | Required |
| `shotAccuracy` | number | Shot accuracy metric | Required, range [0, 1] |

---

## Entity: PatternData

**Purpose**: Container for pattern tracking during current game session.

### Fields

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `targetZones` | number[] | Shot target distribution (10 zones) | Required, length 10 |
| `shotAngles` | object | Angle type counts | Required |
| `reactionTimes` | number[] | Array of reaction times | Required |
| `paddleHits` | object | Paddle hit position distribution | Required |

### Default Values

```javascript
{
  targetZones: Array(10).fill(0),
  shotAngles: { flat: 0, steepUp: 0, steepDown: 0 },
  reactionTimes: [],
  paddleHits: { top: 0, middle: 0, bottom: 0 }
}
```

---

## Relationships Summary

```
LearningData (root)
  ├─ Pattern[] (1-to-many, max 50)
  └─ GameSummary[] (1-to-many, max 50)

GameState (runtime only)
  ├─ Ball
  ├─ Paddle (player)
  └─ Paddle (AI)

PlayerProfile
  └─ PatternData
```

---

## Storage Schema

### localStorage Key Structure

| Key | Type | Description |
|-----|------|-------------|
| `pong_game_state` | string (JSON) | Full LearningData object |
| `pong_settings` | string (JSON) | Game settings (optional) |

### JSON Schema

```json
{
  "version": 3,
  "metadata": {
    "lastSaved": "2026-02-11T07:00:00.000Z",
    "totalGamesPlayed": 15
  },
  "player": {
    "highScore": 12,
    "totalScore": 85,
    "gamesWon": 8
  },
  "aiLearning": {
    "modelVersion": "v1",
    "lastTrained": "2026-02-11T07:00:00.000Z",
    "totalTrainingIterations": 15,
    "patterns": [
      {
        "type": "movement",
        "frequency": 0.8,
        "confidence": 0.9,
        "data": { /* pattern-specific data */ },
        "lastSeen": "2026-02-11T07:00:00.000Z"
      }
    ],
    "recentGames": [
      {
        "gameId": "game_20260211_001",
        "timestamp": "2026-02-11T07:00:00.000Z",
        "playerScore": 5,
        "aiScore": 3,
        "winner": "player",
        "duration": 180,
        "rallyCount": 42
      }
    ]
  }
}
```

---

## Data Lifecycle

1. **Initialization**: On first load, create default LearningData with empty patterns
2. **Game Start**: Create new GameState for the session
3. **During Game**: Record pattern data to runtime PatternData
4. **Game End**:
   - Add GameSummary to recentGames
   - Update Pattern[] based on PatternData
   - Update player statistics
   - Evict old data if exceeding limits
5. **Persistence**: Debounced write to localStorage (1 second after inactivity)
6. **Migration**: On load, run incremental migrations based on version number

---

## Validation Summary

### Validation Rules

| Rule | Description | Error Handling |
|------|-------------|----------------|
| V1 | All required fields present | Use default values, log warning |
| V2 | Type constraints satisfied | Cast if possible, reject if incompatible |
| V3 | Range constraints satisfied | Clamp to valid range, log warning |
| V4 | Array length limits enforced | LRU eviction, log eviction |
| V5 | Timestamp validity | Use current time if invalid |
| V6 | JSON parse errors | Use default state, notify user |
| V7 | Quota exceeded | Clear old data, retry |

### Migration Paths

| From | To | Migration Steps |
|------|-----|-----------------|
| v0 | v1 | Add aiLearning structure, initialize empty patterns |
| v1 | v2 | Add pattern lastSeen timestamps, migrate existing patterns |
| v2 | v3 | Add recentGames array, initialize empty |

---

**Phase 1 Status**: ✅ Data Model Complete
**Next**: Module Interface Contracts
