# ura pacman

<p align="center">
  <img src="assets/demo.gif" width="640" alt="pacman maze chase">
</p>

Close-up maze chase written in Ura. Same six `.ber` maps as the old C game: `1` wall, `0` path, `P` player, `C` dot, `X` ghost, `E` exit.

Ghosts hunt with breadth-first search. A depth-first walk rejects a map whose dots cannot all be reached. The last pellet wins.

The main view stays centered on Pac-Man. The mini-map in the top-right shows the whole maze.

## Run

```
ura install
ura main.ura -O3
./main
./main maps/006.ber
```

Needs `libsdl2`.

Open `assets/demo.mp4` for the full clip.

## Keys

- arrows or WASD — move
- Space — pause
- R — retry
- P — next level after a clear
- Esc — quit

## Built with

| Tool | Used for |
|---|---|
| [Ura](https://github.com/uranest/ura) | the compiler |
| [core](https://github.com/uranest/core) | Ura standard library: Array, String, File, io, os, time, Heap |
| [graphics](https://github.com/uranest/graphics) | window, color and events over SDL2 |
| [cstd](https://github.com/uranest/cstd) | C standard library bindings under core |
| [SDL2](https://github.com/libsdl-org/SDL) | the window, keys and pixels under graphics |

More about Ura: [uranest.github.io/website](https://uranest.github.io/website)
