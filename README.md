# Not-So Bizarre Adventures of Corey

A 2D platformer made in C++ with [raylib](https://www.raylib.com). Play as
Corey, clear every enemy in three stages, then beat the Bringer of Death.
It runs on Windows and in the browser.

## Stages

| Stage | Enemies |
| --- | --- |
| 1 | Mushrooms and a slime |
| 2 | More mushrooms and slimes |
| 3 | Two huntresses that throw spears |
| Boss | The Bringer of Death |

A stage ends when all of its enemies are defeated.

## Controls

| Key | Action |
| --- | --- |
| Left / Right | Run |
| X | Jump |
| Down | Crouch |
| Down + X | Drop through a platform |
| Z | Attack |
| Z, then Z again | Combo attack |
| P | Pause or resume |
| ~ | Show or hide the volume slider (Left / Right to change it) |
| Esc | Quit (Windows only) |

To start, press V on Windows or click "Click to start" in the browser.

## Building

You need [CMake](https://cmake.org) 3.21 or newer and
[Ninja](https://ninja-build.org). The Windows build also needs MinGW (g++),
and the web build needs [emsdk](https://emscripten.org).

### Download the boss sprites first

The Bringer of Death sprites are not in this repository, because their
licence does not allow redistributing them. Before building:

1. Download `Bringer-Of-Death.zip` for free from
   [Clembod's itch.io page](https://clembod.itch.io/bringer-of-death-free).
2. Extract it into `resources/enemies` so that this file exists:
   `resources/enemies/Bringer-Of-Death/SpriteSheet/Bringer-of-Death-SpritSheet.png`

CMake stops with a reminder if the file is missing. You only need this to
build from source, the ready-made game already includes the sprites.

### Windows

    cmake --preset desktop
    cmake --build --preset desktop
    cd build/desktop
    ./game.exe

The game loads `resources` from the folder it is started in, so run it from
inside `build/desktop`.

### Web

    cmake --preset web
    cmake --build --preset web
    python -m http.server 8000 -d build/web

Then open http://localhost:8000. Opening `index.html` directly does not
work, because the game has to come from a web server.

To put the game online, upload `index.html`, `index.js`, `index.wasm`,
`index.data` and the `start` folder from `build/web`.

### If raylib or emsdk is somewhere else

- raylib is expected in `C:/raylib/raylib`. Change `RAYLIB_DIR` in
  `CMakeLists.txt` to use another folder. If it is not found, CMake
  downloads raylib 6.2.
- emsdk is expected in `C:/raylib/emsdk`. Change `toolchainFile` in
  `CMakePresets.json` to use another folder.

## Project layout

| Path | Contents |
| --- | --- |
| `src/` | Game code: the player, enemies, platforms and main loop |
| `resources/` | Sprites, backgrounds, music and fonts |
| `web/` | Title screen page and pixel font for the web version |
| `CMakeLists.txt` | Build rules for both versions |
| `CMakePresets.json` | The `desktop` and `web` build settings |

## Credits

- **Developer:** Faizan Ali
- **Logo:** Areeba Ghafoor
- **Backgrounds, platforms and fighter:** Brullov Art
- **Bringer of Death sprites:** [Clembod](https://clembod.itch.io/bringer-of-death-free)
- **Music:** Toby Fox, Rush E by Fanchen, Xasthur, hkmori
