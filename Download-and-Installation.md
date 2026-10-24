# Download and Installation

This page explains how to get a game and run it on your computer. There are two ways to play:

- **Download a ready-to-run build** from the website (recommended).
- **Run from source** by cloning the game's repository (for developers and curious players).

---

## Supported platforms

| Game | Linux | Windows |
|------|:-----:|:-------:|
| Frogger | ✅ | ✅ |
| Pac-Man | ✅ | ❌ |
| Space Invaders | ✅ | ✅ |
| Tetris | ✅ | ✅ |

The up-to-date list is always on the [[Games]] page.

---

## Option 1: Download a ready-to-run build

1. Open the website: https://minigame-tech.github.io
2. Choose a **game**, go to the **Download** section and download.
3. Download the `.zip` archive for your operating system.
4. Extract the archive to a folder of your choice.
5. Run the executable inside the folder (see the instructions for your system below).

### Windows

1. Right-click the downloaded `.zip` file and choose **Extract All…**.
2. Open the extracted folder and double-click the game's `.exe` file.

> Windows may show a "Windows protected your PC" warning, because the executables are not digitally signed. If you downloaded the file from the official website, click **More info** and then **Run anyway**.

### Linux

1. Extract the archive:

        unzip game_name.zip -d game_name
        cd game_name

2. Make the file executable (only needed the first time):

        chmod +x game_name

3. Run it:

        ./game_name

---

## Option 2: Run from source

Running from source requires the tools of the language each game is written in. Every repository also contains its own README with more details.

### Frogger and Pac-Man (Python)

**Requirements**

- Python 3.10 or later for Frogger, Python 3.8 or later for Pac-Man
- `pip`
- Tkinter (Frogger). It is usually bundled with Python. On some Linux distributions it must be installed separately:

        # Fedora
        sudo dnf install python3-tkinter

        # Debian / Ubuntu
        sudo apt install python3-tk

**Steps**

    git clone https://github.com/SalvoCodes-developer/Frogger.git   # or: https://github.com/minigame-tech/PacMan.git
    cd Frogger                                                      # or: cd PacMan
    pip install pygame
    python main.py

### Space Invaders (C# / .NET)

**Requirements**

- The **.NET SDK** version specified in the repository's `global.json` ([download](https://dotnet.microsoft.com/download))
- Git

**Steps**

    git clone https://github.com/minigame-tech/SpaceInvaders.git
    cd SpaceInvaders
    dotnet run --project src/Space_Invaders.Game

---

### Tetris (C# / .NET)

**Requirements**

- The **.NET SDK** version specified in the repository's `global.json` ([download](https://dotnet.microsoft.com/download))
- Git

**Steps**

    git clone https://github.com/minigame-tech/Tetris.git
    cd Tetris
    dotnet run --project src/Tetris.Game

---

## Building a standalone executable

You can create a build that does not require Python or .NET on the target machine.

**Pac-Man (Windows)**

Double-click `build_exe.bat`, or run:

    pip install pyinstaller pygame
    pyinstaller pacman.spec --noconfirm

The executable is created in the `dist/` folder.

**Space Invaders (Windows and Linux)**

    # Windows
    dotnet publish src/Space_Invaders.Game -c Release -r win-x64 --self-contained -o dist/win-x64

    # Linux
    dotnet publish src/Space_Invaders.Game -c Release -r linux-x64 --self-contained -o dist/linux-x64

The executable is created in the corresponding `dist/` folder.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `Permission denied` when launching on Linux | Run `chmod +x game_name` and try again. |
| `No module named 'pygame'` | Install it with `pip install pygame`. |
| `No module named 'tkinter'` (Frogger, Linux) | Install the Tkinter package for your distribution (see above). |
| `dotnet: command not found` or SDK version error | Install the .NET SDK version listed in `global.json`. |
| No sound or missing graphics | Make sure you extracted the whole archive and did not move the executable out of its folder. |

If the problem persists, open an issue by following [[Reporting Issues]].

---

[[← Back to Home]](https://github.com/minigame-tech/minigame-tech.github.io/wiki)