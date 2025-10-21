# Tic Tac Toe - React Game

A beautiful, mobile-responsive Tic Tac Toe game built with React, featuring a modern UI with gradient backgrounds, animations, and a game history feature.

## Features

- **Classic Tic Tac Toe Gameplay**: Play against a friend in the timeless game
- **Mobile Responsive**: Optimized for all screen sizes (desktop, tablet, mobile)
- **Game History**: Travel back in time to any previous move
- **Winner Highlighting**: Winning squares are highlighted with animations
- **Modern UI**: Beautiful gradient backgrounds and smooth animations
- **New Game Button**: Quickly restart for another round

## Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **CSS3** - Styling with flexbox and responsive design
- **JavaScript (ES6+)** - Game logic

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn

### Installation

1. Clone the repository or navigate to the project directory:
```bash
cd May-18-2025---Windsurf-test
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:3000`

### Build for Production

To create a production build:
```bash
npm run build
```

To preview the production build:
```bash
npm run preview
```

## How to Play

1. The game starts with Player X
2. Click on any empty square to place your mark (X or O)
3. Players alternate turns
4. The first player to get 3 marks in a row (horizontally, vertically, or diagonally) wins
5. If all squares are filled and no player has won, the game is a draw
6. Use the "New Game" button to start a fresh game
7. Click on any move in the game history to go back to that point in the game

## Project Structure

```
├── index.html              # Main HTML file
├── package.json           # Project dependencies and scripts
├── vite.config.js         # Vite configuration
├── src/
│   ├── main.jsx          # Application entry point
│   ├── App.jsx           # Main game component with logic
│   ├── styles.css        # Global styles and responsive design
│   └── components/
│       ├── Board.jsx     # Game board component
│       └── Square.jsx    # Individual square component
```

## Mobile Responsiveness

The game is fully responsive with breakpoints at:
- **Desktop**: > 768px (large squares, full layout)
- **Tablet**: 480px - 768px (medium squares)
- **Mobile**: 320px - 480px (smaller squares, optimized layout)
- **Extra Small**: < 320px (minimum viable layout)

## Game Logic

The game implements:
- Winner detection for all possible winning combinations
- Draw detection when the board is full
- Move history tracking
- Time travel to previous game states
- State management using React hooks (useState)

## Customization

You can easily customize the game by modifying:
- **Colors**: Update the gradient and color scheme in `src/styles.css`
- **Board Size**: Modify the square dimensions in the CSS
- **Animations**: Adjust transition and animation properties
- **Game Rules**: Modify the `calculateWinner` function in `App.jsx`

## License

This project is open source and available for educational purposes.

## Contributing

Feel free to fork this project and submit pull requests with improvements!
