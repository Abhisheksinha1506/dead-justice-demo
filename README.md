# Dead Justice — Harbor Area Fan Tribute

![Concept art: A woman in a dark coat hides behind cargo crates as armed guards sweep a night harbour with torchlight.](docs/concept-art.svg)

## Overview

Dead Justice is a fan tribute to Cat Mother Ltd.'s 2003 third-person
action/adventure prototype — one of the few archives in this collection
that ships **real source code**: 95 Lua data scripts plus DirectX9 `.fx`
shader definitions, released under GPL (content) / BSD (engine) before the
studio closed. This tribute rebuilds the **Harbor Area** demo level as a
top-down 2D stealth-action game: infiltrate a night-time harbor yard,
neutralize or evade 12 patrolling thugs, and reach the pier exit.

You play **Harley**, the demo's controllable character. The simulation is
driven by numbers recovered verbatim from the source: player speeds
(sneak 0.75 / walk 1.4 / run 3.2 / crouch 1.0 / roll 3.8 m/s), three
weapons with authentic stats (M16, Beretta, shotgun — damage, ammo, fire
rate, spread, range attenuation, recoil), melee strikes with the original's
+100 backstab bonus, material-based footstep noise, and an enemy AI state
machine (patrol → alert → fight) lifted from `thug_AI.lua`.

## Background and history

Cat Mother Ltd. (Helsinki-area Finnish studio, www.catmother.com) developed
an in-house C++/DirectX9 3D engine and used it for two projects: the
commercial game *Dead Justice* and this playable prototype, published as
open source around 2003–2004 on catmother.sourceforge.net. The demo cast
Harley and a heroine through a harbor infiltration scenario — stealth,
cover, patrols, and environmental explosives — tech-showcasing HLSL pixel
shaders, volumetric shadows, morph-target facial animation, scripted
particles and cut scenes, and material-based audio.

The archive preserves the game's data layer: `harbor_area.lua` defines the
level, all 13 enemy placements with per-enemy AI tuning, breakable objects
and triggers; `thug_AI.lua` implements the full combat state machine;
`player_base.lua`/`hero.lua` define movement, weapons inventory, and
physical combat; `weapons/*.lua` + `projectiles/*.lua` give exact ballistics.
What did not survive is the engine itself and all art/audio — hence the
2D remake.

## Features

- **Stealth systems** — light-level vision (darker = harder to spot),
  distance-attentuated vision cones (inner 40° sure-thing, outer 90°
  partial), material-scaled footstep noise (sand quiet, metal loud),
  crouch-walk and sneak modes, and noise-based alert propagation
- **12 unique enemies** — the actual harbor roster: Exit Guard (M16),
  Backup (M16), Jack (M16), George/Tim/Sam/Shooter/Joe (shotguns),
  Bert/Hart/Bill/Ronald (Berettas), each with its source AI knobs
- **Real weapon stats** — M16 25-rd auto, Beretta 12-rd semi, shotgun
  15-pellet spread; linear damage falloff, per-shot recoil error,
  reload, unlimited reserve
- **Melee depth** — strike and kick with front-arc checks; attacks from
  behind deal 115 damage (the source's backstab sector bonus) — the
  fastest way to thin a patrol
- **Sandbox tools** — throwable shell distractors (Z), roll dodges,
  peek sidesteps, explosive barrels/crates/welding gas with 10 m AoE,
  destructible electric boxes
- **Enemy tactics** — patrol waypoint loops with scan pauses, alert
  investigation of last-known position, fight strafing/shot-bursts,
  close-quarters melee, random evades, and low-health retreats
- **Night harbor rendering** — lamp-lit darkness with personal glow,
  translucent enemy vision cones (amber = suspicious, red = engaged),
  detection meters, tracers, particles, and a full HUD

## How to play / controls

Open `game/index.html` in any modern browser — no build step, no server.

| Input | Action |
|---|---|
| WASD / arrows | Move (screen-relative) |
| Mouse | Aim |
| Left click | Fire |
| Right click | Melee strike |
| F | Kick |
| X | Roll (brief dodge) |
| C | Crouch (toggle) |
| SHIFT (hold) | Sneak |
| CTRL or ALT (hold) | Walk |
| Z | Throw shell distraction |
| R | Reload |
| TAB | Cycle weapon (M16 → Beretta → Shotgun) |
| Q / E | Peek left / right |
| ENTER | Deploy / return to title |

Objective: cross the yard — past the container stacks, through or around
the storage building, beyond the forklift park — and step into the green
pier-exit zone at the far east edge. Getting shot drains HP; at 0 you go
K.I.A. and return to the title. Score = kills × 100 + time bonus.

Tactical notes: sand is the quietest surface; the metal dock strip is
loud. Crouch-moving halves enemy detection rate. Shooting alerts every
enemy in earshot — suppress wisely or use silenced positioning. Backstab
unaware patrols from behind their vision cone. Red barrels and green gas
cylinders are your friends: 60 HP to detonate, ~150 damage in 10 m.

## Getting started / how to run

1. Download or clone this repository.
2. Open `game/index.html` directly in a browser (file:// works — everything
   is local files, no network needed).
3. Press ENTER on the title screen to deploy.
4. Developers: `node game/tests/smoke.js` runs the headless sim test suite
   (21 assertions covering movement, ballistics, stealth, AI, and win/lose).
   Lint all JS with `for f in game/js/*.js game/tests/*.js; do node --check
   "$f"; done` — see `BUILD_COMMANDS.txt`.

## Game content / modes

One mode: the Harbor Area infiltration. The 160 × 100 m yard contains a
south-west sand lot, a container yard to the north, the two-aisle storage
building at center-east, a forklift park, chainlink fences (bullets pass
through, per the original's shoot-through material rule), and the pier
exit. Thirteen enemies are defined in the source; twelve are fielded (one
is reserved for a cut scene). There are no pickups or upgrades — stealth
and tactics are the progression.

## Project structure

```
README.md            this file
TITLE.txt            canonical title
DESCRIPTION.txt      one-paragraph summary
TOPICS.txt           repository topics
TODO.md              roadmap
LICENSE              MIT (tribute code; original content remains GPL)
BUILD_COMMANDS.txt   lint + smoke commands
docs/                build plan, known issues, playtest notes
wiki/                markdown wiki + generated index.html
game/
  index.html         entry point
  css/style.css      page styling
  js/data.js         world, materials, weapons, enemy roster (from source)
  js/sim.js          stealth/action simulation core
  js/render.js       canvas renderer, lighting, vision cones, HUD
  js/game.js         input + main loop
  tests/smoke.js     Node test suite (21 assertions)
```

## Roadmap / known issues

See `docs/KNOWN_ISSUES.md` for the full list. Headline gaps vs. the
original: top-down camera instead of third person; no cut scenes; no
audio; simplified enemy fight "sequences"; unlimited ammo reserve; peek is
a sidestep rather than a true corner-lean. `TODO.md` tracks candidates:
2.5D camera, scripted intro, positional audio, and more levels if the
cm-gfx art packs surface.

## Credits

- **Original game**: Dead Justice prototype by Cat Mother Ltd.
  (design Olli & Sami Sorjonen; programming Jani Kajala lead, Toni
  Aittoniemi; level scripting Sorjonen/Kajala/Aittoniemi) — 2002–2003.
- **Source material**: `dead-justice-demo-original-source-code.zip` and
  `-original-documents.zip` in this archive (GPL-licensed content,
  BSD-licensed engine per readme_dj.txt).
- **This tribute**: code, layout, rendering, and balance interpretation
  by the Game Factory pipeline. No original art or audio is used.

## Disclaimer / fan project

This is an unofficial fan-made tribute created for preservation and
playability. It is not affiliated with Cat Mother Ltd. (defunct), its
founders, or any rights holder. All gameplay code, visuals, and level
layout here are new; only factual data (weapon stats, enemy roster, AI
tuning, speeds, damage values) is derived from the GPL-licensed source
scripts included in the archive. The original game's name and credits are
used for historical reference only.

## License

MIT License — see `LICENSE` — applies to the tribute code and
documentation produced by this project. The underlying source scripts
this tribute references are GPL-licensed by their original authors; this
project does not relicense them.
