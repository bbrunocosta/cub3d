_*This project was created as part of the 42 curriculum by bcosta-b and osousa-d.*_

# cub3D

## Description

cub3D is a first-person 3D maze renderer written in C using MiniLibX. Inspired by Wolfenstein 3D, the project explores raycasting, computer graphics, mathematical algorithms, texture mapping, and keyboard event handling.

The engine generates a first-person perspective from a two-dimensional map using the Digital Differential Analyzer (DDA) algorithm to locate wall intersections. Wall textures are selected according to the orientation of the surface hit by each ray.

### Architecture

| Component | Responsibility |
| --- | --- |
| `src/scene/` | Scene parsing, map validation and resource cleanup |
| `src/engine/controls/` | Keyboard events and player movement |
| `src/engine/render/` | Raycasting, wall projection and texture mapping |
| `src/engine/platform/` | MiniLibX integration and graphics resource management |
| `includes/` | Project headers |
| `textures/` | Wall textures in XPM format |
| `minilibx-linux/` | Linux graphics library |

## Instructions

### Requirements

- Linux with an X11 graphical environment
- C compiler and GNU Make
- MiniLibX for Linux
- X11, Xext, zlib and libbsd development libraries

On Debian or Ubuntu, install the dependencies with:

```sh
sudo apt update
sudo apt install build-essential libx11-dev libxext-dev zlib1g-dev libbsd-dev
```

Install or obtain [MiniLibX for Linux](https://github.com/42Paris/minilibx-linux)
in the repository root, in a directory named `minilibx-linux/`. It must contain
`mlx.h` and the library's Makefile. The project Makefile does not download
MiniLibX; it runs `make -C minilibx-linux` to build the library before linking
the executable.

### Compilation

From the root of the repository:

```sh
make
```

The Makefile builds the `cub3D` executable and compiles MiniLibX when its static library is missing.

| Command | Description |
| --- | --- |
| `make` | Build the project |
| `make clean` | Remove object files and clean MiniLibX |
| `make fclean` | Clean build files and remove the executable |
| `make re` | Rebuild the project |

### Execution

```sh
./cub3D maps/example.cub
```

Replace `maps/example.cub` with the path to a valid scene file.

### Controls

| Key | Action |
| --- | --- |
| W | Move forward |
| S | Move backward |
| A | Move left |
| D | Move right |
| Left arrow | Rotate left |
| Right arrow | Rotate right |
| ESC | Exit the program |
| Window close button | Exit the program |

### Scene format

The program accepts a `.cub` file containing four directional wall textures, floor and ceiling colors, and a map.

```text
NO textures/north.xpm
SO textures/south.xpm
WE textures/west.xpm
EA textures/east.xpm

F 64,64,64
C 135,206,235

11111111
10000001
10000001
100N0001
10000001
11111111
```

| Identifier | Description |
| --- | --- |
| `NO` | North-facing wall texture |
| `SO` | South-facing wall texture |
| `WE` | West-facing wall texture |
| `EA` | East-facing wall texture |
| `F` | Floor RGB color |
| `C` | Ceiling RGB color |
| `0` | Empty map cell |
| `1` | Wall |
| `N`, `S`, `E`, `W` | Player starting position and orientation |

RGB components must be between 0 and 255. The map must be enclosed by walls and appear last in the scene file. Spaces are significant in the map and must be preserved. Texture paths are relative to the directory from which the program is run. Invalid scene configurations must produce `Error` followed by an explicit error message.

The wall colors come from the XPM images, not from RGB values in the `.cub` file. In the textures provided in `textures/`, `NO` uses `north.xpm` (reddish tones), `SO` uses `south.xpm` (blue tones), `WE` uses `west.xpm` (green tones), and `EA` uses `east.xpm` (brown tones). Change the corresponding XPM image or texture path to change a wall face's appearance.

### Rendering pipeline

1. Parse and validate the scene configuration.
2. Initialize the player and graphics resources.
3. Cast one ray for each screen column.
4. Traverse the map using DDA until a wall is reached.
5. Calculate the perpendicular wall distance and projected column height.
6. Select the directional texture and calculate texture coordinates.
7. Draw the floor, ceiling and textured wall columns into the image buffer.
8. Display the frame and process player input.

## Resources

- 42 cub3D subject, version 12.0 — project requirements and scene format (official subject available through the 42 intranet).
- [Lode's Computer Graphics Tutorial — Raycasting](https://lodev.org/cgtutor/raycasting.html) — raycasting, DDA and wall projection.
- [MiniLibX for Linux](https://github.com/42Paris/minilibx-linux) — graphics library source code.
- [MiniLibX documentation](https://harm-smits.github.io/42docs/libs/minilibx) — images, windows and events.

### Use of AI

ChatGPT was used as a learning and development aid for understanding raycasting, the DDA algorithm, wall projection, texture coordinates and texture orientation. It also assisted with Makefile troubleshooting, cross-platform MiniLibX questions, sample scene files, invalid-map test cases and drafting this README.

AI-generated explanations and suggestions should be reviewed and tested by the project authors, who are responsible for understanding and defending the implementation.