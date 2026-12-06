# Evidence

Unlike most zips in this batch, this archive ships **real source**:
`dead-justice-demo-original-source-code.zip` (146 KB, 95 files) — the game's
Lua scripts plus `.fx` shader definitions. `dead-justice-demo-original-
documents.zip` has the readme (GPL license, Cat Mother Ltd. 2002-2003,
credits: design Olli/Sami Sorjonen, programming Jani Kajala) and nfo.

## What the source confirms
- Title: Dead Justice, 3rd-person action/adventure prototype, DirectX9/HLSL
- Playable character: **Harley** (hero.lua, 537 lines) — one of two leads
- Level: **Harbor Area** (harbor_area.lua, 1029 lines) — storage building,
  sand lot, container yard, pier exit trigger
- Weapons with exact stats: M16, Beretta, shotgun (weapons/*.lua,
  projectiles/*_shot.lua)
- Enemy AI: full state machine in thug_AI.lua (742 lines) — patrol paths,
  head-turning look sequences, alert/fight states, fight event sequences
- Enemy roster: 13 named thugs with individual weapons and AI knobs
- Systems: noise model (createNoise), material-based footstep noise,
  breakable objects (barrels/crates/gas/extinguishers/eboxes), cut scenes,
  stealth via light level + vision cones

## Coverage gaps remaining: 0 for mechanics; visuals/audio/cutscenes adapted
