# Sketch App (work in progress)

A web app for practicing sketching from reference images. The idea: choose a mode, get a reference image and draw it on the canvas, for example "Speed Sketch" with a time limit per image.

<img width="1443" height="925" alt="image" src="https://github.com/user-attachments/assets/40eb8fee-d49e-43cc-bb31-7ada4d581117" />

## Stack

Frontend: React, TypeScript, Redux Toolkit, Konva, React Query, Tailwind CSS / SCSS, Vite
Backend: Node.js, Express, TypeScript, Firebase Firestore

## Done

- Menu with sketching modes (Speed Sketch page is implemented)
- Drawing canvas on Konva: round, square and line brushes, brush size, color picker and palette, eraser
- Undo / redo (Ctrl+Z / Ctrl+Y) and keyboard shortcuts ([ and ] for brush size, B / E for brush / eraser)
- Tool state in Redux Toolkit; debounced brush settings to avoid re-rendering the whole UI
- REST API for reference images: add an image with tags, get random images by tag (API key check, error handling)
- Speed Sketch page loads a reference image from the API

## Planned

- Timer and next image for Speed Sketch
- Other modes: Limited Strokes, Memory Reference, One Line, Random Prompt
