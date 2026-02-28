# Premium Chess Game

A modern, production-ready chess game built with React, TypeScript, and TailwindCSS. Features premium design, smooth animations, and advanced gameplay options.

![Premium Chess Game](https://img.shields.io/badge/React-18.2-blue) ![TypeScript](https://img.shields.io/badge/TypeScript-5.2-blue) ![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-38bdf8)

## ✨ Features

### Gameplay
- **Player vs Player** - Play locally with a friend
- **Player vs AI** - Challenge the computer with 3 difficulty levels (Easy, Medium, Hard)
- **Drag-and-Drop** - Intuitive piece movement with smooth animations
- **Move Validation** - Automatic legal move highlighting
- **Pawn Promotion** - Choose queen, rook, bishop, or knight
- **Game End Detection** - Checkmate, stalemate, draw by repetition, 50-move rule

### Timer System
- **Bullet** (2 min + 1 sec increment)
- **Blitz** (5 min + 3 sec increment)
- **Rapid** (10 min + 5 sec increment)
- **Custom** - Set your own time controls
- Visual time bar with warning colors

### Premium UI/UX
- **Glassmorphism Design** - Modern frosted glass effects
- **Dark & Light Themes** - Seamless theme switching
- **Animated Backgrounds** - Beautiful gradient animations
- **Smooth Animations** - Powered by Framer Motion
- **Responsive Design** - Works on desktop, tablet, and mobile
- **Move History Panel** - Track all game moves
- **Sound Effects** - Subtle, premium audio feedback

### Game Management
- **Undo/Redo** - Take back moves
- **Save/Load** - Store games in local storage
- **Board Flip** - View from either perspective
- **Game Statistics** - Track wins, losses, and performance
- **Settings** - Customize your experience

## 🚀 Tech Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: TailwindCSS 3.4
- **State Management**: Zustand
- **Chess Logic**: chess.js
- **Animations**: Framer Motion
- **Build Tool**: Vite 5
- **Code Quality**: ESLint + TypeScript

## 📁 Project Structure

```
premium-chess-game/
├── public/
│   └── chess-icon.svg
├── src/
│   ├── components/
│   │   ├── Board/
│   │   │   ├── ChessBoard.tsx      # Main board component
│   │   │   ├── ChessPiece.tsx      # Individual piece component
│   │   │   └── ChessSquare.tsx     # Square component
│   │   ├── Panels/
│   │   │   ├── Timer.tsx           # Timer component
│   │   │   ├── MoveHistory.tsx     # Move history panel
│   │   │   └── GameControls.tsx    # Control buttons
│   │   └── Modals/
│   │       ├── PromotionModal.tsx  # Pawn promotion modal
│   │       ├── GameOverModal.tsx   # Game over modal
│   │       └── SettingsModal.tsx   # Settings modal
│   ├── context/
│   ├── hooks/
│   │   └── useGameStore.ts         # Zustand store
│   ├── lib/
│   │   ├── chess.ts                # Chess logic wrapper
│   │   └── soundManager.ts         # Sound effects
│   ├── types/
│   │   └── index.ts                # TypeScript types
│   ├── utils/
│   │   └── helpers.ts              # Utility functions
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── index.html
├── package.json
├── tsconfig.json
├── tailwind.config.js
└── vite.config.ts
```

## 🛠️ Installation

### Prerequisites

- Node.js 18+ and npm/yarn/pnpm

### Steps

1. **Clone or navigate to the project directory:**

```bash
cd premium-chess-game
```

2. **Install dependencies:**

```bash
npm install
# or
yarn install
# or
pnpm install
```

## 🎮 Running the Game

### Development Mode

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

The game will open automatically at `http://localhost:3000`

### Production Build

```bash
npm run build
# or
yarn build
# or
pnpm build
```

### Preview Production Build

```bash
npm run preview
# or
yarn preview
# or
pnpm preview
```

## 🎯 How to Play

### Starting a Game
1. Choose "PvP" for local multiplayer or "vs AI" to play against the computer
2. Select your preferred timer mode (Bullet, Blitz, Rapid, or Custom)
3. Start playing!

### Making Moves
- **Click-to-move**: Click a piece to select it, then click a valid destination
- **Drag-and-drop**: Drag a piece to a valid square

### Game Controls
- **Undo/Redo**: Take back or restore moves
- **Flip Board**: Rotate the board 180°
- **Save Game**: Save current game to local storage
- **Load Game**: Resume a saved game
- **Settings**: Customize theme, sounds, and gameplay options

### Pawn Promotion
When a pawn reaches the opposite end of the board, a modal appears to choose the promotion piece (Queen, Rook, Bishop, or Knight).

## ⚙️ Configuration

### Timer Settings
Default times can be configured in `src/hooks/useGameStore.ts`:

```typescript
const getDefaultTimeForMode = (mode: TimerSettings['mode']) => {
  const times = {
    bullet: 120000,      // 2 minutes
    blitz: 300000,       // 5 minutes
    rapid: 600000,       // 10 minutes
    custom: 600000,
  };
  return times[mode];
};
```

### Theme Colors
Customize the color scheme in `tailwind.config.js`:

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        // Add your custom colors here
      },
      dark: {
        bg: '#0a0a0f',
        surface: '#12121a',
        // More dark theme colors
      },
      light: {
        bg: '#f8fafc',
        surface: '#ffffff',
        // More light theme colors
      },
    },
  },
}
```

## 🧪 Code Quality

### Type Checking
```bash
npm run typecheck
```

### Linting
```bash
npm run lint
```

## 🚀 Performance Optimization

The project includes several optimizations:

1. **Code Splitting**: Vite automatically splits vendor chunks
2. **Lazy Loading**: Components are optimized for tree-shaking
3. **Efficient State Management**: Zustand prevents unnecessary re-renders
4. **Memoization**: React.memo and useCallback used where appropriate
5. **CSS Optimization**: TailwindCSS purges unused styles in production

### Additional Optimization Tips

1. **Bundle Analysis**: Use `rollup-plugin-visualizer` to analyze bundle size
2. **Image Optimization**: Use WebP format and lazy loading for images
3. **Service Worker**: Add a service worker for offline support
4. **Caching**: Implement proper HTTP caching headers
5. **CDN**: Serve static assets from a CDN for production

## 📱 Browser Support

- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Mobile browsers: iOS Safari 14+, Chrome Mobile

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Follow the existing code style
2. Add tests for new features
3. Update documentation as needed
4. Run type checking and linting before committing

## 📝 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- [chess.js](https://github.com/jhlywa/chess.js) - Chess logic library
- [Framer Motion](https://www.framer.com/motion/) - Animation library
- [Zustand](https://github.com/pmndrs/zustand) - State management
- [TailwindCSS](https://tailwindcss.com/) - Utility-first CSS framework

## 📧 Support

For issues, questions, or suggestions, please open an issue on the project repository.

---

**Enjoy playing premium chess! ♟️**