# Bash 2048

A simple terminal-based version of the classic **2048** game built entirely in **Bash**. I started from an existing open-source version and modified it for my Unix Systems class at IUP (Fall 2026).

## What I changed

* **Scoring:** merged tiles now award double points (`T2048.sh`)
* **Login message:** my `.bashrc` shows the local weather when I log in

## Features

* Play 2048 directly from the terminal
* Supports board sizes from **3×3 to 9×9**
* Customizable target tile (2048, 4096, etc.)
* Save and reload games
* Score tracking and game timer
* Colored terminal interface
* Supports both **WASD** and **Arrow Key** controls

## Getting Started

Make the script executable and run it:

```bash id="7t2l1o"
chmod +x T2048.sh
./T2048.sh
```

Or simply:

```bash id="b4qqzu"
bash T2048.sh
```

## Controls

| Key   | Action     |
| ----- | ---------- |
| W / ↑ | Move Up    |
| A / ← | Move Left  |
| S / ↓ | Move Down  |
| D / → | Move Right |

## Options

Run with a larger board:

```bash id="7c7e85"
./T2048.sh -b 5
```

Change the winning tile:

```bash id="ql0x5e"
./T2048.sh -t 4096
```

Reload a saved game:

```bash id="a14kve"
./T2048.sh -r
```

View all available options:

```bash id="p6n0t4"
./T2048.sh -h
```

## Implementation Details

The game uses Bash arrays to store the board state and implements the complete 2048 game logic, including:

* Tile movement and merging
* Random tile generation
* Move validation
* Win/loss detection
* Persistent save and reload functionality

The project also includes atomic save operations to prevent save-file corruption and supports configurable gameplay settings through command-line arguments.

## Credits

* Original game: [bash2048 by mydzor](https://github.com/mydzor/bash2048) (license in `LICENSE-bash2048`)
* Version I started from: Raithu Reddy
* Changes listed above: Zachary Jordan
