# 3D Flocking simulation

A real-time 3D Boids flocking simulation built for the web browser using Three.js and custom GLSL shaders.

## Features

- **Custom GLSL Shaders**: Velocity-based color gradients, Fresnel edge lighting, additive ribbon trails, and post-processing bloom.
- **Geometric Boids**: Switch between three 3D shapes (*Cyber Dart*, *Octahedron*, and *Delta Wing*) with aerodynamic banking turns.
- **Cyberspace Atmosphere**: Infinite perspective cyber-grid, floating digital dust particles, and interactive 3D pointer force fields (Attract / Repel).
- **Control Panel**: Real-time adjustments for boid count, flocking forces (Separation, Alignment, Cohesion), speed, perception radius, trails, and color palettes.

## Controls

- **Left Drag**: Orbit camera
- **Scroll**: Zoom in / out
- **Mouse Move**: Apply 3D attraction or repulsion force
- **Control Panel (Top-Right)**: Customize geometry, colors, and simulation parameters

## Usage

Open `index.html` directly in any modern web browser. No build steps or local server required (an internet connection is needed to load Three.js and Tailwind CSS via CDN).

## Tech Stack

- HTML5 / Tailwind CSS
- JavaScript (Spatial Hash Grid for fast neighbor lookup)
- Three.js & GLSL Shaders

## Acknowledgments

This project was created with the support of **Google Gemini**.

## Screenshots
![image](img/screenshot_01.png)