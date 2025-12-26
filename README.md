# Asteroids Game 🚀

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md)
[![es](https://img.shields.io/badge/lang-es-yellow.svg)](README.es.md)

A classic Asteroids game clone built with Python and Pygame. Control a spaceship, destroy asteroids, and survive as long as possible.

## 🎮 Description

This project is an asteroids game implemented from scratch using object-oriented programming. The player controls a triangular ship that can rotate and move, shooting projectiles to destroy asteroids that spawn from the edges of the screen.

### Project Goals

- Introduction to multi-file Python projects
- Practice with external library documentation (Pygame)
- Practical application of object-oriented programming
- Collision management and simple game physics

## 📋 Prerequisites

- **Python 3.13+** installed
- **uv** (Python project/package manager)
- Access to a Unix-like shell (bash, zsh)
- **For WSL users**: X11 server configured (WSLg with X11)

## 🛠️ Installation

### 1. Clone or navigate to the project

```bash
cd asteroids-game
```

### 2. Set up the virtual environment

```bash
# Pin Python version
uv python pin 3.13

# Create virtual environment
uv venv

# Activate the virtual environment
source .venv/bin/activate
```

You should see `(asteroids-game)` at the beginning of your terminal prompt.

### 3. Install dependencies

```bash
uv add pygame==2.6.1
```

### 4. Verify Pygame installation

```bash
uv run -m pygame
```

Should display information about the installed Pygame version.

## 🎯 How to Play

### Run the game

```bash
uv run main.py
```

### Controls

- **W**: Move forward
- **S**: Move backward  
- **A**: Rotate left
- **D**: Rotate right
- **SPACE**: Shoot
- **Close window**: Exit game

### Objective

Destroy asteroids by shooting them before they collide with your ship. Large asteroids split into smaller asteroids when destroyed.

## 🐧 Note for WSL Users

If you're running the game on WSL (Windows Subsystem for Linux), the code includes specific X11 configuration:

```python
os.environ['SDL_VIDEODRIVER'] = 'x11'
os.environ['DISPLAY'] = ':0'
```

This is necessary because Wayland on WSLg has poor performance with graphical applications. If you experience performance issues, make sure WSLg is properly configured on your system.

## 📁 Project Structure

```
asteroids-game/
├── main.py              # Main entry point
├── player.py            # Player class
├── asteroid.py          # Asteroid class
├── asteroidfield.py     # Asteroid spawner
├── shot.py              # Projectile class
├── circleshape.py       # Base class for circular objects
├── constants.py         # Game constants
├── logger.py            # Logging system
├── pyproject.toml       # Project configuration
└── README.md            # This file
```

## 🎨 Features

- ✅ Realistic movement physics
- ✅ Collision system
- ✅ Asteroids split when destroyed
- ✅ Shooting system with cooldown
- ✅ Procedural asteroid generation
- ✅ Game event logging

## 🔧 Technologies

- **Python 3.13**
- **Pygame 2.6.1**
- **uv** for dependency management

## 📝 License

Educational project - feel free to use and modify.