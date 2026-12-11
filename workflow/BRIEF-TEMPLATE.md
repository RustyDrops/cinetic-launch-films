# Gate-First Brief — <Product> Launch Film

Date: <date>. Ordered by: <owner>.

## Pick and why
Subject: **<product, one line what it is>**.
Chosen because it has the best real assets on disk right now:
- <working thing: app / emulator / build, with path>
- <real screenshots / photos, with path and count>
- <any prior video or motion proof, with path>

## Goal
A trailer-style launch film, ~<30-40>s, <1920x1080>, MP4 with sound,
directed like a trailer (not a logo fade, not a slideshow):
Story in five lines:
1. <the problem, visual>
2. <the turn>
3. <the signature move>
4. <the proof montage>
5. Payoff: <end line>

Beats (each 0.8-2.2s inside sections; every join carries the watched object):
1. <beat: what is seen, what moves, the type line, the sound>

## Tool
cinetic (https://github.com/Leonxlnx/cinetic, MIT), installed via
`npx skills add Leonxlnx/cinetic` into the job workdir, Remotion kit as
shipped, its BRIEF/BEATS workflow, frames.mjs QA tools, and licensed
sound/music catalogues with CREDITS.md written as part of the job.

## Non-goals
- No posting anywhere, no GitHub push, no library filing — the owner
  approves the exact version first.
- No invented UI or imagery; the product's real assets are the product shots.
- No changes to the source project the assets came from (read-only).

## Scope (exact files)
- Ember workdir: <path>
- Ember may: <install, scaffold, copy listed assets, write film code, fetch
  catalogue sound/music, launch the master render detached>
- Delivery folder: <path>

## Frozen gate (QA, personally, before anything is called ready)
1. MP4 exists, ffprobe: target resolution/fps, duration in range, video +
   audio streams present.
2. Full watch end to end + 36-frame sheet + join frames: no dead holds
   >2.2s, no empty/black frames, cuts land on beats.
3. Hero visibility: the product appears in most sheet frames at hero size.
   A film of type with no product in it is an automatic FAIL.
4. Text safe zones: no caption touches the product UI at any beat, checked
   full size and phone size against the hero's closest approach.
5. Motion proof: frame-diff inside each action beat shows real motion.
6. Sound present, loudness/true peak measured, CREDITS.md complete.
7. QA line stated in the delivery message: what was watched, at what size,
   what failed.

## Stop condition
One run per authorization, step/effort budget: <...>. If the lane is busy,
wait — do not launch a duplicate. A fix round needs its own authorization
and a named failure. No relaunch loops.

## Approval point
QA → deliver MP4 + stills to the owner → owner approves the exact version
before any post, push, or reuse.
