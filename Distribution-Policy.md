# Distribution Policy

This page explains how the games in the Minigame Tech catalog are distributed: where to get them, which platforms are supported, and under which terms they can be used.

---

## Where to get the games

Official builds are published only through:

- The project website: https://minigame-tech.github.io
- The GitHub repositories linked on the [[Games]] page

Files downloaded from any other source are not maintained by this project, and we cannot vouch for their content.

---

## Platform availability

Availability depends on each game and is shown on the [[Games]] page:

| Game | Linux | Windows |
|------|:-----:|:-------:|
| Frogger | ✅ | ✅ |
| Pac-Man | ✅ | ❌ |
| Space Invaders | ✅ | ✅ |
| Tetris | ✅ | ✅ |

Not every game is released for every operating system at the same time. A missing platform does not mean it will never be supported: new builds are added as they are tested and ready. Planned releases are tracked on the [[Roadmap]].

Where a game is written in a portable language, you can always build and run it yourself from source. See [[Download and Installation]].

---

## Pricing

All the games currently available are **free to download and play**.

Original games, once released, may be distributed under different terms. Any change will be announced on the website and on this page before it takes effect, and it will never apply retroactively to a game you have already downloaded.

---

## Licensing

### Source code

The source code of the available games is released under the **MIT License**. You are free to use, copy, modify and distribute it, provided that the copyright notice and the license text are included. The full text is in the `LICENSE` file of each repository.

### Original names, artwork and sprites

The games are non-commercial, fan-made educational remakes. The titles, characters, artwork and sprites of the original games remain the property of their respective owners and are **not** covered by the MIT License of this project.

| Game | Original rights holder |
|------|------------------------|
| Frogger | Konami |
| Pac-Man | Namco (Bandai Namco) |
| Space Invaders | Taito Corporation |
! Tetris | Konami |

This project is not affiliated with or endorsed by any of them.

### Third-party components

| Component | Used by | Author |
|-----------|---------|--------|
| [g2d](https://github.com/tomamic) graphics library | Frogger, Pac-Man | Prof. Michele Tomaiuolo |
| [Raylib-cs](https://github.com/raylib-cs/raylib-cs) / [raylib](https://www.raylib.com/) | Space Invaders, Tetris | Raylib-cs contributors / Ramon Santamaria (@raysan5) |
| [Pygame](https://www.pygame.org/) | Frogger, Pac-Man | Pygame community |

Each component remains under its own license.

---

## Redistribution

You may share the games and their source code under the terms of the MIT License. If you redistribute a build, please:

1. Keep the license text and copyright notice.
2. Link back to the original repository.
3. Do not present the project as your own work or as officially endorsed by the original rights holders.

---

## Security of downloads

Windows executables are not digitally signed, so your system may show a warning when you run them. If you want to be completely sure about what you are running, you can build any game from source. To report a security problem, follow the `SECURITY.md` file of the relevant repository.

---

## Questions

For questions about distribution or licensing, see [[Reporting Issues]].

---

[[← Back to Home]](https://github.com/minigame-tech/minigame-tech.github.io/wiki)