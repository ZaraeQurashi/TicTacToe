# TicTacToe — AI Game

A  TicTacToe game made with Python using Pygame where you play against an AI that uses Minimax and Alpha-Beta Pruning to find the best moves.

## Overview

This project lets you play TicTacToe against a computer. You can choose to play as X or O and the computer automatically takes the other side.

Pygame is used for the game interface and the games' logic are kept in a separate Python file.

## How It Works

The project is split into two main files:

- **`runner.py`** — Handles the Pygame window, board, buttons and player input.
- **`tictactoe.py`** — Contains the game logic, possible moves, winner detection and AI.

### AI Implementation

The computer uses the **Minimax algorithm** to look through possible moves and pick the best one.

- X tries to get the highest score (+1).
- O tries to get the lowest score (-1).
- Draws are worth 0.

I also added **Alpha-Beta Pruning** to skip over moves that don't need to be checked. This makes the AI more efficient without affecting its decisions.

Because the AI plays optimally, it should never lose against someone who also plays perfectly.

## Setup

1. Install Python.
2. Install Pygame:

```bash
pip install pygame
```

3. Make sure these three files are in the same folder:
   - `runner.py`
   - `tictactoe.py`
   - `OpenSans-Regular.ttf`

4. Run the game:

```bash
python runner.py
```
