# Gomoku AI Solver

This project implements an AI solver for the Gomoku game (Five in a Row) using Python. It supports two modes:

- Play as Human vs AI
- Watch AI vs AI

AI has two implementations:

- Minimax
- Alpha-Beta Prunning

## Description

Gomoku is a board game played on a 15x15 grid. Players alternate turns placing their mark (X or O), aiming to get five in a row vertically, horizontally, or diagonally.

## Features

- Board size: variable (mainly 15x15)
- Turn-based play between Human and AI or two AIs
- Input validation and game-over detection
- AI decision making
- GUI

## How to Run

1. Make sure you have Python 3 installed.
2. Create and activate a virtual environment (optional but recommended):

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
```

3. Install required packages (if any):

```bash
pip install -r requirements.txt
```

4. Run the main program:

```bash
python main.py
```

5. Choose a mode and start playing/watching.
