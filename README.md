# Vardashan — structured Mobile Edition baseline

Extract the entire archive and open `index.html` in a browser. No build step, dependencies or connection required. Alternatively run `python -m http.server 8000` in this directory.

## Active files
- `index.html`: HUD, embedded SVG icons and entry point.
- `css/style.css`: base styles and original cinematic styles.
- `css/hud.css`: desktop HUD, weather overlays and combat HUD.
- `css/mobile.css`: mobile layout and special-skill styling.
- `js/engine.js`: original complete JavaScript, byte-for-byte unchanged. It is loaded as a classic script after the markup.

## Reserved modules
The other JavaScript files in `js/`, `js/maps/` and `js/magic/` are documented placeholders, not active implementations. The current engine shares state and relies on declaration hoisting and initialization order. Extract systems incrementally, testing each move before loading new files. Do not load empty placeholders as if they provide functionality. Multiplayer, inventory, desert, spell discovery, incubation and mastery loss are not implemented in this baseline.

`assets/` is reserved for future local assets; the current game is procedural.

## Validation
The JavaScript engine is unchanged, the three CSS files concatenate to the original stylesheet in the same order, and the local entry-point references and ZIP integrity were checked. No browser playtest was performed for this packaging revision.
