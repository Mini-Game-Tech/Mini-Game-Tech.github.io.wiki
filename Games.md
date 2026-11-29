# Games

All games in the Minigame Tech catalog are built from scratch as remakes of classic arcade titles. Each one is released as a ready-to-run download, and the full source code is available on GitHub.

For installation steps, see [[Download and Installation]].

---

## Catalog overview

| Game | Status | Language | Linux | Windows | Source |
|------|:------:|----------|:-----:|:-------:|--------|
| [Frogger](#frogger) | Available | Python | ✅ | ✅ | [Repository](https://github.com/minigame-tech/Frogger) |
| [Pac-Man](#pac-man) | Available | Python | ✅ | ❌ | [Repository](https://github.com/minigame-tech/PacMan) |
| [Space Invaders](#space-invaders) | Available | C# (.NET) | ✅ | ✅ | [Repository](https://github.com/minigame-tech/Space-Invaders) |
| [Tetris](#tetris) | Available | C# (.NET) | ✅ | ✅ | [Repository](https://github.com/minigame-tech/Tetris) |

---

## Frogger

A recreation of the 1981 Konami arcade classic. Guide the frog across busy roads, then hop onto moving logs and turtles to cross the river. Fall in the water or get hit by a vehicle and you lose a life.

<!-- ![Frogger gameplay](images/frogger-gameplay.png) -->

**Features**

- 4 road lanes and 4 river lanes with varied obstacles and speeds
- Full audio: background music, jump effects and distinct death sounds
- Interactive main menu with keyboard and mouse support and a built-in controls tutorial
- Scoring: 100 points per crossing, 500 points (5 crossings) to win
- 3 lives, with respawn and Game Over / Victory screens

**Controls**

| Key | Action |
|:---:|--------|
| `↑` `↓` `←` `→` | Move the frog |
| `R` | Restart (on Game Over / Victory screen) |
| `M` | Return to the menu (on Game Over / Victory screen) |

**Technical details**

| | |
|---|---|
| Language | Python 3.10+ |
| Audio | Pygame |
| Graphics | g2d (bundled) |
| License | MIT |

---

## Pac-Man

A faithful remake of the classic maze game. Eat all the dots while avoiding the ghosts, use the tunnels to wrap around the maze, and don't get caught.

<!-- ![Pac-Man gameplay](images/pacman-gameplay.png) -->

**Features**

- Classic mechanics: Pac-Man movement, maze wrap-around tunnels, dot consumption and ghost behaviors
- Retro sound effects managed through Pygame
- Lightweight engine built on the g2d library

**Controls**

| Key | Action |
|:---:|--------|
| `↑` `↓` `←` `→` or `W` `A` `S` `D` | Move Pac-Man |
| `Enter` | Select / confirm |

**Technical details**

| | |
|---|---|
| Language | Python 3.8+ |
| Audio | Pygame |
| Graphics | g2d |
| License | MIT |

---

## Space Invaders

A remake of the classic fixed-shooter, written in C# on .NET with [Raylib-cs](https://github.com/raylib-cs/raylib-cs) for rendering, input and audio. Game logic is kept separate from the presentation layer, so it can be unit-tested.

<!-- ![Space Invaders gameplay](images/space-invaders-gameplay.png) -->

**Features**

- Player ship with horizontal movement, firing cooldown and limited lives
- Invader grid that moves sideways and descends, with two animation frames
- Destructible shields and a bonus mystery UFO
- Score counter, high score and increasing difficulty
- Sound effects, music, main menu, Game Over screen and explosion animations
- Frame-rate independent movement based on delta time

**Controls**

| Key | Action |
|:---:|--------|
| `←` `→` or `A` `D` | Move the ship |
| `Space` | Shoot |

---

## Tetris

A remake of the classic Russian puzle game, written in C# on .NET with [Raylib-cs](https://github.com/raylib-cs/raylib-cs) for rendering, input and audio. Game logic is kept separate from the presentation layer, so it can be unit-tested.

**Features**
- Score counter, high score and increasing difficulty
- Sound effects, music, main menu, Game Over screen
- Frame-rate independent movement based on delta time

**Controls**
| Key | Action |
|:---:|--------|
| Directional Key | Rotate the piece and fall down |
| Space | The piece fall down immediatly|
| P | Pause |
| ESC | Exit |
---

**Technical details**

| | |
|---|---|
| Language | C# on .NET (SDK version defined in `global.json`) |
| Library | Raylib-cs |
| Platforms | Windows 11, Linux |
| License | MIT (source code only) |

---

## Running from source

Each repository includes build and run instructions in its README. In short:

- **Frogger**: `pip install pygame`, then `python main.py`
- **Pac-Man**: `pip install pygame`, then `python main.py`
- **Space Invaders**: `dotnet run --project src/Space_Invaders.Game`
- **Tetris**: `dotnet run --project src/Space_Invaders.Game`

---

## Legal notice

Frogger, Pac-Man, Space Invaders and Tetris are trademarks and copyrighted works of their respective owners. These are non-commercial, fan-made educational projects and are not affiliated with or endorsed by them. Original artwork and sprites remain the property of their owners and are not covered by the licenses of this project's source code.

---

[[← Back to Home]](https://github.com/minigame-tech/minigame-tech.github.io/wiki)