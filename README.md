# La Schiappa Pizzeria — interactive 3D floor plan

A to-scale, interactive 3D model of the pizzeria floor plan. It is a single static page (`index.html`) with no build step. It loads three.js from the jsDelivr CDN, so it needs an internet connection.

## What you can do in it

- Tap or click a room (or its name along the top) to zoom in and see its size and contents.
- **Walk inside**: first-person walk-through. On a phone use the on-screen arrows and drag to look; on a laptop use W A S D or the arrow keys and drag with the mouse.
- **Evening**: switch between day and evening lighting.
- **More**: wall height, string lights, slow spin, turn 90°, and show/hide the scale ruler.

## Deploy on Vercel

1. Push this folder to a GitHub repository.
2. In Vercel choose **Add New → Project**, import the repository, and deploy. Framework preset: **Other**. No build command or output directory is needed.

Or from this folder with the Vercel CLI: `npx vercel --prod`.

## Run locally

Open `index.html` through any static server, for example `npx serve .` or `python3 -m http.server`.

## Notes

- Walls, doors and windows are traced from the floor plan at 35.86 px per foot.
- The pickup window, patio, furniture and the round logo sign are design additions; the logo is a placeholder.
