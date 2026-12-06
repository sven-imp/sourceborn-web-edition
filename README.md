# SOURCEBORN Web Edition

A browser-based 3D movement shooter and physics sandbox inspired by the feel of Source-style arena movement. The project uses a single standalone HTML file and renders the arena with Three.js.

## Features

- First-person movement with sprinting, crouch-jumps, air strafing, and bunny-hop momentum
- Railgun firing and target elimination
- Gravity tether for holding and throwing physics objects
- Remote-detonated explosive charges
- Procedural industrial arena textures, animated drones, and HUD telemetry
- Desktop pointer-lock controls and mobile touch controls

## Run locally

From the repository root, start any static file server:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000/sourceborn_3d_fps_sandbox.html](http://localhost:8000/sourceborn_3d_fps_sandbox.html).

An internet connection is required for the first load because the game uses Tailwind CSS, Three.js, and Tone.js from CDNs.

## Controls

| Action | Desktop |
| --- | --- |
| Move | `WASD` or arrow keys |
| Jump / bunny-hop | `Space` |
| Sprint | `Shift` |
| Crouch-jump | `Ctrl` |
| Fire railgun | Left mouse |
| Gravity tether hold / throw | `Q` |
| Place / detonate explosive | `G` |
| Reset arena | `R` |

Mobile touch controls are shown on narrow and touch-oriented devices.
