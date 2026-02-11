# Research Report: Browser Pong Game with Learning AI

**Branch**: `001-add-pong-ai`
**Date**: 2026-02-11
**Phase**: Phase 0 - Research Complete

## Executive Summary

Research completed for four critical technical areas: AI learning algorithms, game physics, localStorage patterns, and difficulty balancing. Key findings support a heuristic-based AI with statistical pattern tracking, fixed-timestep physics for smooth gameplay, robust localStorage with graceful degradation, and logarithmic difficulty progression with clear caps.

---

## 1. AI Learning Algorithms

### Decision: Heuristic-Based AI with Statistical Pattern Tracking

**Rationale**: This approach provides immediate gameplay (physics-based behavior from game 1) combined with gradual improvement (pattern-based learning). It offers the best balance of implementation complexity, performance, and player experience.

**Implementation Approach**:
- Weighted prediction system: shot position (35%), angle (30%), timing (20%), paddle hit (15%)
- Pattern recognition: Track where player aims, reaction timing, shot angle preferences
- Adaptation: Adjust AI response speed and prediction accuracy based on accumulated data

**Performance Characteristics**:
- Code complexity: ~150 lines vs 500+ for neural network
- Prediction time: <1ms per frame
- Memory footprint: ~2KB total
- Transparency: All decisions are debuggable and explainable

**Alternatives Considered and Rejected**:

| Alternative | Rejected Because |
|-------------|------------------|
| Neural Networks | Overkill for Pong, black-box decisions, heavy implementation, requires training data before gameplay works |
| Q-Learning | Exploration phase ruins UX (AI makes random mistakes while learning), complex state space, unnecessary for simple game |
| Markov Chains | Over-engineered, memory-intensive, difficult to tune for smooth progression |
| Template Matching | Memory-intensive pattern storage, less flexible than statistical tracking |

**Key Implementation Considerations**:
- Start with simple physics-based AI (immediately playable)
- Collect player behavior data in background
- Gradually incorporate learned patterns with increasing weight
- Maintain minimum reaction time to prevent unbeatable AI

---

## 2. Pong Game Physics

### Decision: Fixed Timestep with Accumulator + Interpolation

**Rationale**: Industry-standard approach for deterministic, frame-rate independent physics. Ensures consistent gameplay across different hardware while maintaining smooth 60 FPS rendering.

**Architecture**:
```javascript
const FIXED_TIMESTEP = 1 / 60;  // 60 physics updates per second
const MAX_FRAME_SKIP = 5;

// Game loop separates physics (fixed) from rendering (variable)
while (accumulator >= FIXED_TIMESTEP) {
  updatePhysics(FIXED_TIMESTEP);
  accumulator -= FIXED_TIMESTEP;
}
const alpha = accumulator / FIXED_TIMESTEP;  // Interpolation factor
render(alpha);
```

**Key Formulas**:

1. **Ball Velocity Initialization**:
   ```javascript
   const angle = (Math.random() * Math.PI / 2) - Math.PI / 4; // -45 to +45 degrees
   const direction = Math.random() < 0.5 ? 1 : -1;
   ball.vx = Math.cos(angle) * ball.speed * direction;
   ball.vy = Math.sin(angle) * ball.speed;
   ```

2. **Paddle Collision (AABB)**:
   ```javascript
   if (ball.x + ball.radius > paddle.x &&
       ball.x - ball.radius < paddle.x + paddle.width &&
       ball.y + ball.radius > paddle.y &&
       ball.y - ball.radius < paddle.y + paddle.height) {
     // Calculate relative hit position (-1 to 1)
     const relativeY = (paddle.y + paddle.height/2) - ball.y;
     const normalizedY = relativeY / (paddle.height/2);
     const maxBounceAngle = Math.PI / 3;  // 60 degrees
     const bounceAngle = normalizedY * maxBounceAngle;
     // Reflect with angle deflection
   }
   ```

3. **Ball Speed Increase**:
   ```javascript
   const speedIncrease = Math.min(speed * 1.05, 800);  // Cap at 800 px/s
   ```

**Edge Case Handling**:

| Issue | Solution |
|-------|----------|
| Ball stuck in horizontal loops | Enforce minimum vertical velocity (50 px/s) + add random angle variation |
| Tunneling (fast ball through paddle) | Subdivide physics steps (4 substeps per frame) |
| Spiral of death (accumulator overflow) | Clamp frameTime to max 250ms |
| Ball behind paddle glitch | Only check collision when ball is approaching paddle direction |
| Paddle overlap | Push ball out of paddle immediately before velocity reflection |

**Performance Optimizations**:
- Use `requestAnimationFrame` for frame timing
- Cache frequently calculated values
- Minimize object creation in hot loops
- Batch canvas drawing operations
- Substep fast-moving objects

---

## 3. localStorage Persistence Patterns

### Decision: JSON Serialization with Debounced Writes + Graceful Degradation

**Rationale**: localStorage is synchronous and blocking, which can cause UI jank if not managed properly. A debounced write strategy ensures smooth gameplay while maintaining data persistence. Graceful degradation allows gameplay even when storage is unavailable.

**Storage Strategy**:

**1. Schema Design**:
```javascript
{
  version: 3,
  metadata: {
    lastSaved: timestamp,
    totalGamesPlayed: 0
  },
  player: {
    highScore: 0,
    totalScore: 0,
    gamesWon: 0
  },
  aiLearning: {
    modelVersion: 'v1',
    lastTrained: timestamp,
    totalTrainingIterations: 0,
    patterns: [
      { type: 'movement', frequency: 0.8, data: [...] },
      { type: 'reaction', frequency: 0.6, data: [...] }
    ],
    weights: new Float32Array(modelWeights),
    recentGames: []  // Limit to last 50 games
  }
}
```

**2. Quota Management**:
- localStorage limit: ~5MB per origin (sufficient for AI learning data)
- Implement LRU eviction when quota exceeded
- Archive old training data (>50 games old)
- Use efficient data types (Float32Array for weights)

**3. Availability Detection**:
```javascript
function storageAvailable(type) {
  try {
    const storage = window[type];
    const x = "__storage_test__";
    storage.setItem(x, x);
    storage.removeItem(x);
    return true;
  } catch (e) {
    return false;  // Unavailable
  }
}
```

**4. Debounced Write Pattern**:
```javascript
let writeTimeout;
function scheduleSave() {
  clearTimeout(writeTimeout);
  writeTimeout = setTimeout(() => {
    localStorage.setItem('gameState', JSON.stringify(getGameState()));
  }, 1000);  // Wait 1 second of inactivity
}
```

**5. Migration Strategy**:
- Version number stored in data
- Incremental migrations (v1→v2→v3)
- Test all migration paths
- Backward compatibility where possible

**Graceful Degradation Hierarchy**:
1. **Full functionality**: localStorage available
2. **Limited functionality**: sessionStorage (lost on close)
3. **No persistence**: In-memory only (game continues, AI doesn't learn between sessions)

**Error Handling**:
- `QuotaExceededError`: Clear old data, compress, retry
- `SecurityError`: User disabled storage, use in-memory fallback
- Parse errors: Use default state, notify user

---

## 4. AI Difficulty Balancing

### Decision: Logarithmic Progression with Hard Caps

**Rationale**: Logarithmic progression provides noticeable early improvements while maintaining playability. Hard caps prevent the AI from becoming unbeatable, ensuring long-term engagement.

**Difficulty Progression Curve**:
```javascript
difficultyLevel = Math.log2(totalGames + 1) / Math.log2(21)  // Scale 0-1
```

**Progression Stages**:

| Games | Difficulty Level | Description |
|-------|------------------|-------------|
| 1-3 | Beginner | Slow reaction (300-500ms), 30-40% intentional errors |
| 4-7 | Intermediate | Moderate reaction (200-300ms), 15-25% errors |
| 8-12 | Advanced | Fast reaction (100-150ms), 5-10% errors |
| 13-20 | Expert | Near-optimal (50-100ms), 0-5% errors |
| 21+ | Master | Capped at expert level (maintains playability) |

**Maximum Difficulty Caps**:

| Parameter | Minimum | Rationale |
|-----------|---------|-----------|
| Reaction Time | 150ms | Prevents impossible returns, human reflex limit |
| Prediction Accuracy | 95% | Allows 5% human error window |
| Ball Speed | 20 px/frame | Playable reflex threshold |
| AI Paddle Speed | 90% of ball max | Prevents perfect tracking |

**Anti-Rubber Banding**:
- AI performance remains consistent regardless of score
- No acceleration when player is winning
- No deceleration when player is losing

**Adaptive Adjustment**:
- Player win rate > 70% → Increase difficulty
- Player win rate < 30% → Decrease difficulty
- Player win rate 40-60% → Maintain current difficulty
- Minimum 5 games before adjustments stabilize

**Feedback Mechanisms**:
- Display "AI Level" after each game
- Show learning progress bar (e.g., "AI has learned 50 new patterns!")
- Visual "thinking" animation on AI paddle before movement
- Paddle movement smoothness varies with difficulty

**Success Metric Alignment**:
- Initial AI win rate: ~30-40%
- After 10 games: ~50-60% (meets spec SC-002: 20% minimum increase)
- Maximum achievable: ~70% (maintains playability)

---

## Implementation Priorities

### Phase 1 Tasks (P1 - MVP):
1. Implement fixed-timestep game loop (Physics)
2. Create basic AI with configurable reaction time (AI Learning)
3. Implement localStorage wrapper with error handling (Storage)
4. Build score tracking and game reset (UI)

### Phase 2 Tasks (P2 - Enhanced AI):
1. Add pattern tracking data structures (AI Learning)
2. Implement weighted prediction algorithm (AI Learning)
3. Add difficulty progression logic (AI Learning)
4. Implement data persistence for learning (Storage)

### Phase 3 Tasks (P3 - Polish):
1. Add visual feedback for AI "thinking" (UI)
2. Implement migration strategy for schema changes (Storage)
3. Add analytics/tracking for learning effectiveness (AI Learning)
4. Optimize performance profiling (All modules)

---

## Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| localStorage unavailable in private browsing | Medium | Graceful degradation to in-memory, notify user |
| Ball physics inconsistencies | High | Fixed timestep, thorough edge case testing |
| AI becomes too difficult | Medium | Hard caps on all parameters, human error injection |
| Performance degradation with learning data growth | Low | Prune old patterns, limit history to 50 games |
| Browser compatibility issues | Medium | Test on Chrome, Firefox, Safari; use vanilla JS |

---

## References and Sources

- Gaffer On Games - Fixed Timestep Game Loop
- MDN Web Docs - localStorage API
- Game Programming Patterns - Game Loop, State Patterns
- HTML5 Canvas API Documentation
- JavaScript Performance Best Practices (MDN)

---

## Appendix: Technology Stack Finalization

| Component | Technology | Rationale |
|-----------|------------|-----------|
| Rendering | HTML5 Canvas | Native browser API, no dependencies, good performance |
| Game Loop | requestAnimationFrame | Browser-optimized, smooth 60 FPS |
| Physics | Vanilla JavaScript | No external libraries, deterministic with fixed timestep |
| Storage | localStorage + JSON | Simple, persistent, sufficient for <5MB data |
| AI Learning | Statistical pattern tracking | Transparent, performant, easy to debug |
| Testing | Manual browser testing | Spec requirement for cross-browser validation |
| Build | None (single HTML file) | Spec requirement, file:// protocol compatible |

**Phase 0 Status**: ✅ COMPLETE
**Ready for Phase 1**: Data Model and Contracts Design
