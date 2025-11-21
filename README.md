# Basketball Court Explorer

A Three.js-based interactive basketball court explorer. Move around the 3D court, switch between first-person and third-person views, and experience smooth controls.

## Features
- Loads a GLB basketball court model
- WASD movement (W: forward, S: backward, A: left, D: right)
- Right-click and drag to rotate player direction
- First-person and third-person camera modes (toggle with `V`)
- Mouse scroll to zoom in/out
- Realistic lighting and shadows
- Responsive UI and controls overlay

## Getting Started

### Prerequisites
- Python (for local server)
- Modern web browser (Chrome, Edge, Firefox, etc.)

### Installation
1. Place your GLB model (default: `last.glb`) in the project folder.
2. Ensure `index.html` and all assets are in the same directory.

### Running Locally
1. Open a terminal in the project folder.
2. Start a local server:
   ```
   python -m http.server 8000
   ```
3. Open your browser and go to [http://localhost:8000/](http://localhost:8000/)

## Controls
| Key/Mouse         | Action                       |
|-------------------|-----------------------------|
| W                 | Move forward                 |
| S                 | Move backward                |
| A                 | Move left                    |
| D                 | Move right                   |
| Right-click+Drag  | Rotate player direction      |
| V                 | Toggle FPV/TPV camera        |
| Mouse Scroll      | Zoom in/out                  |

## Customization
- Change the GLB model by updating `CONFIG.modelPath` in `index.html`.
- Adjust movement speed, camera height, and other parameters in the `CONFIG` object.

## Troubleshooting
- If the model does not load, check the filename and path in `CONFIG.modelPath`.
- Use a local server (not direct file open) to avoid CORS issues.

## License
MIT

---
Created using Three.js.
