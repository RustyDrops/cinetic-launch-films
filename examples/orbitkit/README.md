# Worked Example — OrbitKit Launch Film

OrbitKit is a round-screen UI for a small ESP32-S3 Muse Gadget. Its real
screens are the film's product shots: nothing in the film is invented UI.

- `BRIEF.md` — the gate-first brief as ordered (2026-12-11).
- `BEATS.md` — Ember's beat sheet, written under cinetic's method.
- `CREDITS.md` — every music/effect source and licence (Mixkit, Kenney CC0),
  fetched from cinetic's catalogues. The music is licensed catalogue music,
  not an original synth track.
- `poster-v2-snow.png` — the snow beat, from v2.
- The film: v2 (37s, 1920x1080, sound) passed QA on 2026-12-11. A fix round
  for caption text overlapping the gadget face on the left side was then
  ordered by the owner; the FIXED version is the example film here, added
  as `orbitkit-launch-film.mp4` once it passes the same QA gate.

Build history, honestly: round 1 rendered 37 seconds of type with the
product missing in every frame (a stale render pipeline) and was killed
externally before finishing. The authorized fix round proved the pipeline
live with test stills, fixed the face, and rendered the master — the agent
hit its step cap waiting on the slow local render, and the film survived
because the render had been launched detached. Both lessons are rules in
`skill/SKILL.md`.
