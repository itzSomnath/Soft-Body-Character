# Soft Body Character – Spring Physics

A squishy, draggable character made of particles and springs.

**Live demo:** https://itzsomnath.github.io/Soft-Body-Character/

## Overview

A jelly-like shape built from particles connected by springs. Drag it with the mouse and it wobbles, stretches and settles back. The **enhanced** version (in its own folder) turns it into a blue character with eyes and antennae.

## Features

- Verlet particles and springs with world bounds
- Drag the character with the mouse
- Enhanced version: 12-point body, eyes, antennae
- Enhanced version: press Space to show the spring skeleton

## How it works

Each `Particle` and `Spring` extends the toxiclibs.js Verlet classes and registers itself with the physics world. Every frame `physics.update()` solves the springs and the body is drawn as a filled shape through the particles.

## Controls

Click and drag the character. In the enhanced version press **Space** to toggle the springs.

## Built with

- JavaScript
- [p5.js](https://p5js.org/)
- [toxiclibs.js](https://github.com/hapticdata/toxiclibsjs)
- HTML
- CSS

## Run it locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

Or serve the folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Project structure

```text
Soft-Body-Character/
├── index.html
├── style.css
├── sketch.js
├── particle.js
├── spring.js
├── Soft Body Character enhanced/
└── README.md
```

## Credits

- Based on Coding Challenge #177 “Soft Body Character” by Daniel Shiffman — The Coding Train.

## Author

**Somnath Low**

- Portfolio: https://somnathlow.vercel.app
- GitHub: [@itzSomnath](https://github.com/itzSomnath)
