# Quickstart Guide: Browser Pong Game with Learning AI

**Branch**: `001-add-pong-ai`
**Version**: 1.0.0

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, or Edge)
- No internet connection required
- No installation or build process needed

### Launching the Game

1. **Locate the game file**:
   - Find `pong-game.html` in the project directory

2. **Open in browser**:
   - Double-click `pong-game.html`
   - Or right-click → "Open with" → Choose your browser
   - Or drag the file into your browser window

3. **Start playing**:
   - The game loads automatically
   - Press any key or click to start

---

## How to Play

### Controls

| Key | Action |
|-----|--------|
| ↑ Arrow | Move paddle up |
| ↓ Arrow | Move paddle down |
| Space | Start new game (when game over) |
| Click "Play Again" button | Start new game |

### Objective

- Hit the ball past the AI's paddle to score
- First to **5 points** wins
- The ball speeds up slightly with each paddle hit

### Gameplay Tips

- **Angle your shots**: Hitting the ball with different parts of your paddle changes the bounce angle
- **Use the edges**: Hitting the ball near the top or bottom of your paddle creates sharper angles
- **Watch the AI**: The AI learns from your playing style over time
- **Stay consistent**: The AI adapts to your patterns, so changing your strategy can confuse it

---

## AI Learning System

### How the AI Learns

The AI opponent tracks several aspects of your play:

1. **Shot Positions**: Where you tend to aim on the AI's side
2. **Shot Angles**: Your preferred bounce angles (flat, steep up, steep down)
3. **Reaction Timing**: How quickly you respond to the ball
4. **Paddle Hits**: Where you typically strike the ball on your paddle

### Difficulty Progression

| Games Played | Difficulty Level | AI Behavior |
|--------------|------------------|-------------|
| 1-3 | **Beginner** | Slow reactions, makes intentional errors (30-40%) |
| 4-7 | **Intermediate** | Moderate speed, fewer errors (15-25%) |
| 8-12 | **Advanced** | Fast reactions, occasional errors (5-10%) |
| 13-20 | **Expert** | Near-optimal performance, rare errors (0-5%) |
| 21+ | **Master** | Maximum difficulty (capped for playability) |

### Learning Indicators

- **AI Level Display**: Shows current difficulty level after each game
- **Learning Progress**: "AI learned X new patterns!" notification
- **Thinking Animation**: Visual indicator when AI is making a decision

### Resetting AI Learning

If you want to start fresh:
1. Play 10-15 games, and the AI will adapt to a new style
2. Or clear your browser data (cookies/cache) to reset completely
3. The AI caps at "Master" level to keep the game enjoyable

---

## Game Features

### On-Screen Display

- **Score**: Player score (left) vs AI score (right)
- **AI Level**: Current difficulty label (Beginner → Master)
- **Messages**: Temporary messages for events like "Point Scored!"
- **Game Over Screen**: Shows winner and final scores

### Persistent Storage

The AI's learning data is saved automatically:
- **localStorage**: Used to store AI patterns and progress
- **Auto-save**: Data saves after 1 second of inactivity
- **Cross-session**: Your AI opponent remembers you between browser sessions

### Storage Status

- **✅ Normal**: "AI learning will persist between sessions"
- **⚠️ Limited**: "Using temporary storage - data lost on close" (sessionStorage)
- **❌ Unavailable**: "No storage available - AI will not learn" (in-memory only)

Common reasons for limited/unavailable storage:
- Private/Incognito browsing mode
- Browser settings blocking storage
- Opening file via certain security restrictions

---

## Expected Timeline

### First Session (5-10 games)

**Game 1**: AI plays randomly (no data yet)
**Games 2-3**: AI begins tracking your patterns
**Games 4-5**: AI starts making predictions, slight improvement

### Second Session (Return next day)

**Game 1**: AI immediately uses learned patterns from previous session
**Games 2-5**: AI refines predictions, becomes more challenging

### After 10+ Games

- AI win rate increases by 20%+ compared to initial games
- AI anticipates your preferred shot angles
- AI reaction time significantly faster
- Games become longer and more competitive

### After 20+ Games

- AI reaches "Expert" or "Master" level
- Most rallies are 10+ hits
- AI makes very few intentional errors
- Challenge focuses on outsmarting AI predictions

---

## Troubleshooting

### Game Won't Start

**Symptom**: Blank screen or "Canvas not found" error

**Solutions**:
- Ensure you're opening `pong-game.html` directly (not the directory)
- Try a different browser (Chrome/Firefox/Safari)
- Check that JavaScript is enabled in your browser

### AI Not Getting Better

**Symptom**: AI plays the same level after many games

**Solutions**:
- Check if storage is available (look for storage warning)
- If in private browsing mode, AI won't learn between sessions
- Ensure you're playing on the same browser/device

### Game Laggy or Slow

**Symptom**: Frame drops, choppy movement

**Solutions**:
- Close other browser tabs
- Check browser extensions (some can interfere)
- Ensure your graphics drivers are up to date

### Ball Gets Stuck

**Symptom**: Ball bouncing horizontally, no one can score

**Solutions**:
- The game includes automatic loop-breaking logic
- Ball will eventually add a random angle variation
- If persistent, refresh the page

### Storage Warning Appearing

**Symptom**: "Storage Unavailable" warning displayed

**Solutions**:
- **First**: Game still works, but AI won't remember you
- **Incognito mode**: Disable private browsing for persistent learning
- **Browser settings**: Enable cookies/localStorage in browser settings
- **Continue playing**: Game is fully functional without storage

---

## Advanced Tips

### Beating the AI

1. **Vary your angles**: Don't always aim for the same spot
2. **Change timing**: Mix fast and slow shots
3. **Use deception**: Hit near the center, then aim for corners
4. **React to AI adaptation**: If AI predicts your pattern, change it

### Measuring Progress

Track your improvement:
- Win rate over the last 5 games
- Average rally length (longer = better)
- Points scored per game
- Difficulty level reached

### Multi-Device Play

- Each device/browser has its own AI learning profile
- Clearing browser data resets AI learning
- Import/export coming in future versions

---

## Technical Details

### Performance

- **Target FPS**: 30+ frames per second
- **Load Time**: < 5 seconds
- **Physics**: Fixed timestep (60 Hz) for consistency
- **Rendering**: Interpolated for smoothness

### Browser Compatibility

Tested and working on:
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

### Data Stored

- AI learning patterns: ~2KB
- Game history (last 50 games): ~5KB
- Total: <10KB (well within 5MB localStorage limit)

### Privacy

- No data sent to any server
- All processing happens locally in your browser
- No tracking or analytics
- Storage is sandboxed to your browser

---

## Getting Help

### Common Questions

**Q: Does the AI cheat?**
A: No. The AI only observes and learns from your playing style. It doesn't see future ball positions or modify game physics.

**Q: Can I play against a friend?**
A: Not currently. This is a single-player game designed for AI learning research.

**Q: Will the AI ever be unbeatable?**
A: No. The AI has maximum difficulty caps (150ms reaction, 95% accuracy) to keep the game enjoyable.

**Q: Can I reset the AI to beginner?**
A: Yes. Clear your browser's local storage for this page, or play consistently differently for 10+ games.

**Q: Does this work on mobile?**
A: The game runs on mobile browsers, but keyboard controls require a physical keyboard or external controller.

---

## What's Next?

### Planned Enhancements (Future Updates)

- Adjustable winning score
- Multiple difficulty presets
- AI personality selection
- Export/import AI profiles
- Statistics dashboard
- Achievement system
- Sound effects
- Mobile touch controls

### Feedback

We'd love to hear your experience:
- How long did it take for you to notice the AI improving?
- What's your highest win rate?
- Any bugs or issues?

---

**Enjoy playing! 🏓**

Last Updated: 2026-02-11
