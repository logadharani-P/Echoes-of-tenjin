# Echoes of Tenjin — Independent 3D reconstruction

This is an **original, fully playable, self-contained WebGL 3D reconstruction based on the user's written gameplay specification**, not a copy of inaccessible Pixelfork project files. The original Pixelfork game's precise source structure, asset models, visual styling, and dependencies could not be verified. Pixelfork generally uses JavaScript and Three.js for 3D; this project instead uses dependency-free WebGL so it works offline without downloaded libraries.

## Start
Extract the ZIP and open `index.html` in a modern desktop or mobile browser supporting WebGL. No installation, server, packages, or network connection required. If a browser restricts local ES modules, run `python -m http.server 8000` in the extracted folder and visit `http://localhost:8000`.

## Play
1. Choose boy or girl. Read the opening story.
2. Move with WASD / arrow keys or touch arrows. Drag to rotate the third-person camera.
3. Press E or Talk/Use near each of the five stalls and both friends, Aiko and Kenji.
4. Visit the boarding pass desk at the pier and then the festival boat.
5. Board within 5 minutes for the successful fireworks ending; otherwise see fireworks from the riverbank.

## Files
- `index.html`: main entry, HUD, character selection, dialogue, mobile controls
- `style.css`: responsive UI
- `src/main.js`: WebGL renderer, procedural 3D assets, camera, player controller, collision, festival scene, NPCs, shops, quest, timer, fireworks and both endings
- `LICENSE`: MIT license
- `ASSET_CREDITS.md`: provenance

## Limitations
Procedural low-poly geometry is used instead of the original Pixelfork meshes, textures, and audio, which were not accessible. Collisions are simple axis-aligned barriers. This is a complete implementation of the described gameplay loop but **not a verified pixel-perfect recreation** of the original.
