---
title: Nine Lives
year: 2026
years: 2024–2026
featured: true
description: A lane-crossing cat game, built on VastGameKit, my own 2D engine.
tech: TypeScript
image: /assets/images/nine-lives.png
image_alt: "Nine Lives: a pixel-art cat about to cross lanes of traffic, train tracks, and a river"
image_bg: "#1b1b2f"
pixel_art: true
links:
  - label: Play in your browser
    url: /games/nine-lives/play/
  - label: Source
    url: https://github.com/Cynicollision/VastGameKit
redirect_from: /tools/vastgamekit/
---

Help a cat make its way across town, in the spirit of Frogger. Hop with the arrow keys or W, A, S, and D. Press M to turn the sound on or off, and P to pause. On a touch screen, steer with one thumb on an on-screen d-pad, on whichever side you choose.

## VastGameKit

Nine Lives is the demo game for VastGameKit, a small 2D game engine for the browser, written in TypeScript and drawn on an HTML canvas. It's built for simple games that can be embedded in a web page. A game describes its actors, scenes, sprites, and sounds up front, and the engine runs them. It handles:

- A fixed-timestep game loop that pauses while the page is hidden
- Scenes with multiple cameras, smooth camera following, fade transitions, and HUD and dialog overlays
- Sprite sheets and frame animation, with flipping, scaling, rotation, and transparency
- Sub-pixel movement and collision detection for rectangles and circles, kept fast by a spatial grid
- Keyboard, mouse, and multi-touch input, with swipes and on-screen buttons and d-pads for phones
- Sound effects and looping music, with volume, stereo panning, and pitch
- Bitmap fonts for crisp pixel-art text
- Timers and game-wide events
- Saved data, like high scores and settings
- Sharp scaling of pixel art to fit any screen
- Optional level design in [Tiled](https://www.mapeditor.org/){:target="_blank" rel="noopener"}, the free map editor

It's the latest version of an engine I've been rebuilding since 2014.
