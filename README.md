# TTRPG Handout Maker

A static, GitHub Pages-friendly browser app for creating printable in-game handouts, notes, letters, clues, and messages for tabletop RPGs.

## Features

- Live handout preview.
- Five built-in themes:
  - Fantasy — parchment scroll
  - Science Fiction — computer tablet
  - Mystery / Occult — manual-typewriter memo
  - Urban Cyberpunk — neon tablet
  - Cozy Fantasy — handwritten stationery
- Adjustable note font size.
- Adjustable vertical text placement.
- Theme-specific fonts, colors, and printable text regions.
- Overflow warning when text no longer fits comfortably.
- PNG download at 1200 × 1600 pixels.
- No server, build step, or external image files required.
- All five PNG backgrounds are embedded directly in `app.js` as base64 data URLs.

## Run locally

Open `index.html` in a browser, or serve the folder with any simple static web server.

## GitHub Pages

Upload the folder contents to a repository and enable GitHub Pages. All project paths are relative, so the app works when hosted from a project subdirectory.

## Background images

The source PNG files used to generate the embedded base64 strings are included in the `generated/` folder for convenience. The running app does not load these files; it uses the embedded strings inside `app.js`.
