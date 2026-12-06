# FAQ

**Is this the real Dead Justice?** No — it's a fan tribute. The real
prototype was a third-person DirectX9 game; this is a top-down 2D
recreation built from its surviving Lua source scripts.

**Can I see the original?** The source zip contains data scripts only —
the engine (C++/DirectX9) was a separate `cm-src` package. The readme
notes content was GPL, engine BSD, hosted at catmother.sourceforge.net
(now defunct; archive.org may have copies).

**Why top-down?** The original 3D engine and art aren't in this archive;
a readable 2D stealth game preserves every recovered mechanic.

**How faithful are the numbers?** Weapon damage, ammo, fire rates, range
attenuation, speeds, HP (100 player / 60 thug), melee/backstab values, and
per-enemy AI knobs are taken directly from the Lua files.

**Does anything carry over from the original save?** No — progress is
session-only; score = kills × 100 + time bonus.
