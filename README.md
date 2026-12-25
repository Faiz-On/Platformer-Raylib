# Not-So Bizarre Adventures of Corey

A platformer made with raylib in C++.

## Building for Windows

    cmake --preset desktop
    cmake --build --preset desktop

Run `build/desktop/game.exe` from inside `build/desktop`.

## Building for the web

    cmake --preset web
    cmake --build --preset web
    python -m http.server 8000 -d build/web

Then open http://localhost:8000 in a browser. Opening `index.html`
directly does not work, it has to come from a web server.

To put the game online, upload `index.html`, `index.js`, `index.wasm`,
`index.data` and the `start` folder from `build/web`.

## Paths

The builds expect raylib in `C:/raylib/raylib` and emsdk in
`C:/raylib/emsdk`. Change `RAYLIB_DIR` in `CMakeLists.txt` or
`toolchainFile` in `CMakePresets.json` if yours are somewhere else. If
raylib is not found there, CMake downloads version 6.2.
