# Asteroids in Python

[Português](README.md) | **English**

A version of the classic Asteroids game that runs in the terminal, written in Python. It was my first PBL project at the State University of Feira de Santana (UEFS), developed for the Algorithms I course.

![Asteroids running in the terminal](https://user-images.githubusercontent.com/91758001/222742980-643e5b5c-5c63-4e07-8840-1727dabdc011.png)

## How to play

| Key | Action |
| --- | --- |
| `←` `→` | Move the ship |
| `Space` | Fire |
| `Esc` | End the game |

- Each destroyed asteroid is worth 10 points.
- Only one projectile can be on screen at a time.
- The game ends when 10 asteroids get past the ship or when one hits it.
- The five best scores are kept until the game is closed.

## How to run

The game was made for **Windows** and requires Python 3.

1. Install the `keyboard` library:

   ```bash
   pip install keyboard
   ```

2. Run the game:

   ```bash
   python asteroids.py
   ```

3. Enlarge the terminal window, so that the whole screen fits.

In VS Code, you can also open `asteroids.py` with the Python extension installed and use the run button.
