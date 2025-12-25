# 3D Renderer (Python, Pygame, Numba)

![3D Renderer Preview](Screenshots/3D-Renderer.PNG)

A lightweight software 3D renderer built in Python using Pygame for the window/input loop and Numba to JIT hot spots. It parses Wavefront OBJ meshes, applies camera/projection matrices, and rasterizes wireframe faces.

## Features
- OBJ mesh loading (e.g., `objects/tree.obj`) with vertex/face parsing
- Software camera with WASD + QE translate and arrow-key pitch/yaw rotation
- Perspective projection and viewport transform to screen space
- Wireframe rendering with optional vertex dots; face-color support
- Simple run loop with FPS display via Pygame
- Numba-accelerated helpers for quick per-frame checks

## Controls
- Move: W/A/S/D (strafe/forward/back), Q/E (up/down)
- Look: Arrow keys (Left/Right yaw, Up/Down pitch)
- Close window: standard window close button

## Getting Started
1) Install Python 3.11+.
2) Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3) Run:
   ```bash
   python main.py
   ```

## Project Structure
- `main.py` — entry point, window loop, loads OBJ and kicks off rendering
- `camera.py` — camera position/orientation, movement controls, view matrix
- `projection.py` — projection matrix and screen transform
- `object_3d.py` — mesh data, screen projection, drawing, and simple animation
- `matrix_functions.py` — transform helpers (translate/scale/rotate)
- `objects/` — OBJ assets (e.g., `tree.obj`)
- `Screenshots/3D-Renderer.PNG` — sample render

## Notable Implementation Details
- Uses homogeneous coordinates for clean matrix composition (model → view → projection → screen)
- Perspective divide and basic clipping guard to avoid off-screen blowups
- Numba JIT on small array checks to keep the per-frame loop responsive
- Wireframe rendering keeps things simple and fast; solid fill could be added later

## Challenges & Lessons
- Managing camera axes after sequential rotations (yaw/pitch) requires re-normalizing/keeping orthogonal basis vectors
- Handling OBJ indexing (1-based) and face definitions with potential slashes needs careful parsing
- Preventing off-screen artifacts after perspective divide by clamping/zeroing out-of-range coordinates
- Balancing clarity with speed: leaning on Numba for hot paths while keeping the rest pure Python for readability

## Possible Next Steps
- Add back-face culling and simple near-plane clipping for cleaner visuals
- Implement filled triangles with a basic rasterizer and depth buffering
- Add lighting (flat/Gouraud) and per-vertex normals from OBJ files
- Expose render settings (colors, movement speed) via a small UI or config
