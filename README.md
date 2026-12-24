# Maze generator

A small Python script that builds a random maze and draws it with `turtle`.

## How it works

1. It starts with a 14 by 14 grid where every cell is closed off.
2. It removes random walls between neighboring cells, and uses a union-find structure to track which cells are connected.
3. It stops when the first cell and the last cell are connected, so there is always a path from one corner to the other.

## Run it

You need Python 3 with `tkinter`, which most installations include.

```bash
git clone https://github.com/AliiAssi/maze-generator.git
cd maze-generator
python maze.py
```

To change the size, edit `d = 14` near the end of `maze.py`.
