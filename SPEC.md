# Mine Sweeper Game Specification

## Project Overview
- **Project name**: Mine Sweeper
- **Type**: Browser-based puzzle game
- **Core functionality**: Classic minesweeper with left-click to reveal, right-click to flag
- **Target users**: Casual gamers

## Visual & Rendering Specification

### Scene Setup
- 2D grid-based rendering using HTML5 Canvas or CSS Grid
- Dark theme with retro-inspired aesthetics
- Grid size: 9x9 (beginner), 16x16 (intermediate), or custom

### Visual Style
- **Color palette**: Dark charcoal background (#1a1a2e), grid cells with subtle borders, neon accent colors
- **Cell states**:
  - Unrevealed: Dark gray (#2d2d44) with subtle inner shadow
  - Revealed empty: Darker (#16162a)
  - Revealed number: Shows count with color coding (1=blue, 2=green, 3=red, etc.)
  - Flagged: Red flag icon (#ff4757)
  - Mine (game over): Red mine icon (#ff4757) on revealed cell
- **Typography**: Monospace font for numbers, clear and readable

### Effects
- Smooth hover highlight on cells
- Flag planting animation on right-click
- Game over/win reveal animation

## Game Mechanics

### Core Rules
- Grid contains hidden mines
- Click to reveal cell
- Numbers indicate nearby mine count (1-8)
- Right-click to toggle flag on suspected mines
- Win: Reveal all non-mine cells
- Lose: Click on a mine

### Difficulty Levels
| Level    | Grid  | Mines |
|----------|-------|-------|
| Beginner | 9x9   | 10    |
| Medium   | 16x16 | 40    |
| Expert   | 30x16 | 99    |

### Features
- Timer tracking game duration
- Mine counter showing remaining unflagged mines
- Reset button (smile face icon)
- First click is never a mine (mine relocated if needed)

## Interaction Specification

### Controls
- **Left-click**: Reveal cell
- **Right-click**: Toggle flag on cell
- **Reset button**: Start new game

## Technical Implementation
- Single HTML file with embedded CSS and JavaScript
- CSS Grid for layout
- No external dependencies (vanilla JS)
- Responsive design

## Acceptance Criteria
1. Game renders a correct grid based on difficulty
2. Left-click reveals cells correctly
3. Right-click toggles flags
4. Numbers display correctly (1-8 adjacent mines)
5. Timer starts on first click
6. Win detection works (all non-mines revealed)
7. Lose detection works (click on mine)
8. First click never hits a mine
9. Reset button starts fresh game
