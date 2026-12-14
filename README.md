# PHANTOM COSMOS

A procedural 3D universe simulator built with Three.js and vanilla JavaScript. Explore stylized star systems in Observer mode or pilot the PHANTOM Explorer in Flight mode.

## Features

- Real-time 3D star systems: Sol, TRAPPIST-1, Kepler-186 and a fictional Alpha Centauri exploration scenario.
- Observer mode with orbit camera, zoom, target lock and celestial body selection.
- Flight mode with a controllable spaceship, chase camera, boost, braking and touch controls.
- Procedural planet surface textures, atmospheres, ring systems, moons, orbital paths and starfields.
- Mission progression, discovery log, local progress persistence and ship telemetry.
- Screenshot capture, fullscreen, pause, ambient synthesized sound and quality controls.
- Responsive interface for desktop, tablet and mobile.

## Run locally

This is a static site. Any local static server works. For example:

```bash
python -m http.server 8080
```

Open `http://localhost:8080` in a modern browser with WebGL enabled and an internet connection for the Three.js CDN module and Google Fonts.

## Deploy

Import the repository into Vercel with the project root as the root directory. No build command is required; `index.html` is served as a static site.

## Controls

| Input | Action |
| --- | --- |
| WASD | Move ship |
| Mouse | Look / steer in Flight mode; drag to orbit in Observer mode |
| Space | Boost |
| C / E | Descend / ascend |
| Shift | Brake |
| Mouse wheel | Zoom in Observer mode |
| V | Toggle modes |
| P | Pause / resume |
| Esc | Release pointer capture |

## Notes

The universe is a stylized procedural simulation, not a physically accurate astronomical scale model. Orbital distances, body sizes and speeds are compressed for navigation and visual readability. Most planetary bodies and system details are illustrative; named real-world systems are presented as simplified visualizations.

Made with 💜 by Phantom.
