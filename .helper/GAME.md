# How Toy Tumble Park (used to be Toy Box Arena) is built (for the suggestions helper)

The whole game is one file, `index.html` (three.js r147, plain JavaScript, no build step). It runs on the website,
inside the iPad app (which loads this website when online), and offline from the app's built-in copy.

## Map of index.html
- **Constants & rules:** `TYPES`, `LABEL`, `SWATCH` (tile pieces); `PLAYER_COLORS`, `PLAYER_NAMES`.
  Rule variables are `let`s (`G`, `BALL_R`, `FRICTION`, `MAX_STROKES`, `BLAST_TIME`, `FISH_TIME`, …) that
  `resetRules()` restores.
- **`TWISTS`**: rule twists for Random Game and the Game Maker. Each is
  `{ id, word, name, desc, color, games: [...], apply: () => { ...change rule variables... } }`.
  Adding a twist is usually a one-line change; if it uses a new variable, also reset it in `resetRules()`.
- **`GAMES`**: one entry per game, plus `GAME_HOWTO`, `SHORT`, and a card in `GAME_CARDS` (home shelf).
  Game ids: lock (Smiley's Lock: timing game on the `#lockScreen` canvas, 15 hits in a row opens it, each miss makes Smiley creepier; 6 misses start Smiley's Maze, a first-person boss fight in its own `maze.scene`; code at `// SMILEY'S LOCK` and `// SMILEY'S MAZE`; numbers are the MAZE_ and LOCK_ constants, keep them unless a suggestion asks; no fast flashing), tnt (TNT Sandbox: no timer or score; stack wood/brick/glass/steel/TNT on a grid; steel only breaks past TNT_STEEL strain, about 3 TNT at once; new kinds go at the END of TNT_KINDS, BOOM, Rebuild; Smiley = a creepy yellow face, code at `// ---- SMILEY`, never add fast flashing and always keep the Run away button; code starts at `// TNT SANDBOX`; block kinds in TNT_KINDS, ready-made buildings in TNT_BUILDINGS; blocks are instanced, not netTracked), marble (Marble Run: a new random twisty track every race down two drops with boosters; your glass marble races 3 robot marbles to the hole; tap/Space = nudge, 3 per race; 3 races, 1st 5 pts / 2nd 3 / 3rd 2 / 4th 1; Workshop arenas work if a tee and hole are joined; random tracks split in two before rejoining: before each race you get 5 s looking at the whole track to pick straight on or the side loop (buttons or arrow keys); one way is secretly faster; after each race the camera zooms out over the track and the faster way glows light blue), snow (Snowball Fort: own snowy-field scene, no tiles; build phase 20 s / 24 snow blocks on your half (tap = +1 layer, max 2), then snowball fight vs robot waves behind their own fort; a 2-high wall hides you (robots hit the wall instead); 3 hits out; score = splats +2 per wave cleared), golf, coins (Coin Dash), potato (Hot Potato Golf), skee (Skee Blast), dig (Treasure Hunt, beach + metal detector), street (Street Hop: lane-hopping town made of rows, hidden power-ups in bushes/fridges/cupboards, 30 s hurry-up sweeper), sand (Sandcastle Smash: stack buckets into walls on a 7x6 plot, waves wear them down, flag tower cannot be rebuilt), bump (Bumper Cars: no-rail rink, steer + boost, bump robot cars off, 3 lives, 60 s turns), clash (Color Clash: the arena footprint becomes a neat grid of neon squares, no square touches its own color even diagonally; a color is called, every other square drops into the abyss; 5-6 colors, countdown 4 s shrinking to 1.5 s, robots sometimes freeze), dom (Domino Topple: drag to draw lines of dominoes on flat tiles, DOM_COUNT 50 dominoes, DOM_BUILD 40 s, then the gold first domino tips and the chain runs; score = dominoes down, +10 if all fall (20+); a new line started on an old domino continues the chain; Undo removes the last line; 🧨 button arms the next domino as an exploding one (DOM_BOOMS 3, Kaboom twist 10): dark red with a sparking fuse, explodes when hit, blows over everything within 2 tiles (DOM_BOOM_R), sets off other exploding dominoes, leaves fire for 3 s; 🦣 Giant button arms a giant domino (DOM_GIANTS 3, Land of giants twist 10): mesh scaled x2 (d.sz), reaches twice as far, jumps gaps, flattens small ones, thuds), blast, rush, splat, race, pitch, bowl, koth, fish.
  golf, coins and potato share the putting physics (`putting()`); `SOON_CARDS` is the "Coming soon" shelf.
- **Rainbow ball:** `rainbowOn()` / localStorage `tba-ball`; player 1's ball cycles colours. Per-player colour picking is still a bigger idea.
- **Grid & physics:** 10×10 tiles, 2 m each, levels 0–2. `setPiece`, `surfaceAt`, `collidersNear`,
  `collide`, `step` (rolling ball). Auto-kerbs are built in `rebuildKerbs`.
- **Each game** has `startX()`, `updateX(dt)` (called from `frame()`), a HUD branch in `renderHud()`, and a
  results branch in `showResults()`. Random arenas come from `randomArenaFor(kind)`.
- **UI:** popups use `sheet(html, wire)`; `toast(msg)` shows big text; `esc()` escapes text for HTML.
  Colors come from CSS variables (`--go`, `--warn`, `--ink`, …).
- **Play Together:** the host streams moving meshes to the other device. Any NEW moving 3D object must be
  registered with `netTrack(mesh, kind, color)`, and the guest needs a matching case in `mirrorMake()`.
  If that's too fiddly for a small idea, reply **later**.

## Style
- Match the surrounding code: short functions, a comment explaining *why*, kid-friendly wording in UI text.
- Keep text plain: no em-dashes in UI copy, and sentence case for buttons ("Play again", not "Play Again").
- Test mentally against the existing flows: home shelf → lobby card → play → results → again/home.
