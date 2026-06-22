# 🎮 Pong Game

A classic Pong game built with HTML, CSS, and JavaScript. Play against an intelligent AI opponent in this retro-styled arcade game with neon aesthetics.

## 📋 Features

- **Player Controls**: Control your paddle with mouse movement or arrow keys (↑/↓)
- **AI Opponent**: Intelligent computer-controlled paddle that adapts to the ball's movement
- **Collision Detection**: 
  - Ball bounces realistically off paddles and walls
  - Spin physics based on paddle hit position
  - Accurate boundary collision detection
- **Real-time Scoreboard**: Track your score and the computer's score
- **Retro Neon Design**: Dark background with glowing green and magenta colors
- **Game Controls**: Press SPACE to start/pause the game
- **Responsive Design**: Works on different screen sizes

## 🕹️ How to Play

1. **Start the Game**: Press the SPACE key to begin
2. **Control Your Paddle**: 
   - Move your mouse up and down, OR
   - Use the UP (↑) and DOWN (↓) arrow keys
3. **Score Points**: Get the ball past the computer's paddle to score
4. **Pause**: Press SPACE again to pause/resume the game

The ball moves with physics-based spin:
- Hit the ball on the top of your paddle for upward spin
- Hit the ball on the bottom of your paddle for downward spin
- Hit the ball in the middle for a straight shot

## 📁 Project Structure

```
Pong---game/
├── index.html      # Game HTML structure
├── styles.css      # Styling and animations
├── script.js       # Game logic and mechanics
└── README.md       # This file
```

## 🚀 Getting Started

### Local Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Soulofghost/Pong---game.git
   cd Pong---game
   ```

2. Open `index.html` in your web browser

3. Start playing!

### Online (GitHub Pages)
Visit: https://soulofghost.github.io/Pong---game/

## 🛠️ Technical Details

### Game Objects
- **Player Paddle**: Left side, controlled by the player
- **Computer Paddle**: Right side, controlled by AI
- **Ball**: Moves around the canvas with velocity and collision physics

### Key Game Mechanics
- **Canvas Rendering**: Uses HTML5 Canvas for smooth graphics
- **Animation Loop**: RequestAnimationFrame for 60 FPS gameplay
- **Collision Detection**: AABB (Axis-Aligned Bounding Box) collision detection
- **AI Algorithm**: Simple tracking algorithm with dead zone to avoid constant movement

### Colors
- **Background**: Dark theme (#0f0f1e, #16213e)
- **Paddles**: Green (#00ff88) for player, Magenta (#ff00ff) for computer
- **Ball**: Yellow (#ffff00)
- **UI Elements**: Neon green with glow effects

## 🎯 Game Rules

- The ball resets to center when it passes either paddle
- First to score wins the rally
- The game continues indefinitely
- Use SPACE to pause/resume anytime

## 🎨 Customization

You can easily customize the game by modifying `script.js`:

```javascript
// Adjust paddle speed (higher = faster)
const paddleSpeed = 6;

// Adjust computer difficulty (higher = slower, easier)
const computerSpeed = 4;

// Adjust ball initial speed
const ballSpeed = 5;
```

## 🤝 Contributing

Feel free to fork this project and make improvements! Some ideas:
- Add difficulty levels
- Add sound effects
- Add particle effects
- Add power-ups
- Multiplayer mode (two players)
- Ball speed increases over time

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Created by [Soulofghost](https://github.com/Soulofghost)

## 🎮 Have Fun!

Enjoy playing! Challenge yourself to beat the AI or share it with friends.

---

**Tips to Win:**
- Use the edges of your paddle to add spin to the ball
- Position yourself early for incoming balls
- The computer has a reaction time delay - use this to your advantage!
