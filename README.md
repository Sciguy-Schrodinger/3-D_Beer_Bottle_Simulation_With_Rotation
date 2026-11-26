# 3D Beer Bottle Simulation

A real-time simulation of a beer bottle with an animated liquid surface, rising bubbles, and interactive rotation with momentum and friction, inspired by the new GTA6 trailer done in C++ and OpenGL!

---

## Features

- **Textured beer bottle** — alpha-blended quad with transparent background (PNG alpha discard)
- **Animated liquid** — procedurally generated cylinder mesh with a wavy top surface, updated every frame
- **Rising bubbles** — 150 point-sprite particles that drift upward, wrap at the surface, and reset at the bottom
- **Diffuse lighting** — directional light (`lightDir`) on the liquid mesh (Lambert shading)
- **Interactive rotation** — left/right arrow keys spin the bottle; momentum + friction make it coast to a stop
- **Frame-rate-independent physics** — velocity, friction, and angle integration all use `deltaTime`
- **Unified model matrix** — bottle, liquid, and bubbles share one `model` matrix, so rotation moves the whole scene together

---

## Requirements

- **C++ compiler** (g++, clang++)
- **OpenGL 3.3+** core profile
- **GLEW**
- **GLFW 3**
- **GLM**
- **STB Image** (`stb_image.h`)
- A PNG texture named `beer_bottle.png` in the working directory

### Linux install (Debian/Ubuntu)

bash
sudo apt install g++ libgl1-mesa-dev libglew-dev libglfw3-dev libglm-dev

build
g++ 3D_beer_bottle_simulation.cpp -lGL -lGLEW -lglfw -o beer_bottle

run
./beer_bottle
