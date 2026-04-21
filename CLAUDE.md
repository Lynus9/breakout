# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the app

Open `breakout.html` directly in a browser — no build step or server required.

From the Claude Code terminal:
```
! start breakout.html
```

## Architecture

`breakout.html` is a self-contained single-file game (HTML + CSS + JS, no dependencies).

Key state variables:
- `state` — game phase: `idle | playing | dead`
- `bricks[]` — array of brick objects, each with `alive`, `hits`, position, and color
- `ball` / `paddle` — position and velocity objects

Game loop runs via `requestAnimationFrame`. Each frame: draw background → draw bricks → update/draw particles → move paddle → update ball physics → draw paddle → draw ball.

Collision detection is AABB (axis-aligned bounding box) for bricks, with angle-based reflection off the paddle based on where the ball hits relative to the paddle center.
