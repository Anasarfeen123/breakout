<div align="center">

# Breakout

A fullscreen take on the arcade classic, made with Python and Pygame. Clear 96 bricks, catch the power-ups and keep the ball alive.

[![Play the browser version](https://img.shields.io/badge/Play%20the%20browser%20version-a84b00?style=for-the-badge)](https://anasarfeen123.github.io/arcade/)

![Breakout in play](sc1.png)

</div>

## Run it

You need Python 3.10 or newer.

```bash
git clone https://github.com/Anasarfeen123/breakout.git
cd breakout
pip install -r requirement.txt
python main.py
```

## Controls

| Key | Action |
|---|---|
| <kbd>Space</kbd> | Start, then launch the ball |
| <kbd>←</kbd> <kbd>→</kbd> | Move the paddle |
| <kbd>Esc</kbd> | Quit |

## Power-ups

You start with 3 lives. About one brick in ten is marked **P** and holds a power-up:

| Power-up | What it does |
|---|---|
| Extra Life | Adds a life |
| Extra Balls | Puts another ball in play, up to 5 |
| Speeddown | Slows the ball for 5 seconds |
| Dash | Speeds the ball up by half |

## How it's organised

| File | What it does |
|---|---|
| `main.py` | Menu, game loop, scoring and power-up effects |
| `paddle.py` | The paddle |
| `ball.py` | Ball movement and bouncing |
| `brick.py` | Brick layout, colours and which bricks hold power-ups |
| `assets/` | Music and sound effects |

![Another moment from the game](sc2.png)
