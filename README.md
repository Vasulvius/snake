# Snake Game

A classic Snake game written in C using ncurses.

## Requirements

- C compiler (gcc/clang)
- ncurses library

**Install on Ubuntu/Debian:**
```bash
sudo apt install build-essential libncurses5-dev
```

## Build & Run

```bash
gcc snake.c -o snake.out -lncurses
./snake.out
```

## Controls

- **Arrow keys**: Move snake
- **Space**: Restart after game over
- **Esc**: Quit

## Features

- Colored terminal interface
- Collision detection
- Real-time scoring
- Border display

## Todo

- [ ] Main menu
- [ ] High scores
- [ ] Difficulty levels