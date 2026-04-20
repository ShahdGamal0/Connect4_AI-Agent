# Connect 4 AI Agent

## Project Overview
This is a Connect 4 game where you play against an AI agent. The AI uses different algorithms to decide its moves. The game continues until the board is full, and the winner is determined by who has more connected-fours.

## Algorithms Implemented

**Minimax** Standard minimax without pruning. Explores all possible moves up to depth K.
**Alpha-Beta Pruning** Optimized minimax that cuts off branches that cannot affect the final decision.
**Expectimax** Handles probability (60% chance disc falls in chosen column, 20% each to neighbors).

## How to Run

### Requirements
```bash
pip install pygame numpy
```

### Run the Game
```bash
python gui.py
```

## How to Play

1. Select an algorithm using the buttons at the bottom
2. Set search depth K using the input box
3. Click on any column to drop your red disc
4. AI will automatically respond with yellow disc
5. Game continues until board is full
6. Winner is the player with more connected-fours

## Game Rules
- **Game does NOT stop at first 4-in-a-row**
- Players keep playing until board is full
- Overlapping fours count (5 in a row = 2 fours)
- Winner has higher total connected-fours count

## Heuristic Function

The AI evaluates board positions using:
- Actual connected-four counts
- Center column control
- 3-in-a-row patterns (potential threats)
- 2-in-a-row patterns (future threats)
- Blocking opponent threats

## Known Issues
- Expectimax is slower due to probability branching
- Higher K values (5+) may cause noticeable delay
