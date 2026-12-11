# Gate-First Brief — OrbitKit Cinetic Launch Film (Ember 1.1 test)

Date: 2026-12-11. Ordered by Rusty: test whether Muse Ember 1.1 can actually use the cinetic tool to make a real, awesome thing, not basic demo stuff.

## Pick and why
Subject: **OrbitKit — the Muse Gadget round-screen UI** (ESP32-S3 gadget).
Chosen over SocialForge/ReachMocha and Rusty Jordan Studios because it has the best real assets on disk right now:
- Working emulator: ~/workspace/gadgets/orbitkit/preview/index.html (v0.7.0, Rusty-approved v0.4.0 baseline, later versions in QA)
- 26 real page screenshots: ~/workspace/gadgets/orbitkit/preview/qa/v7-all/01-home.png … 26-game-over.png, plus launcher/gallery/settings shots in preview/qa/
- A prior 95s demo video (video/v9/) proving the UI moves: shake-for-snow, spinning launcher, paged menus, Orbit Catch game
SocialForge assets are flat social graphics; Studios assets are sparse. OrbitKit is a product you can *watch being used* — that is what a trailer needs.

## Goal
A trailer-style launch film, ~30-38 seconds, 1920x1080, MP4 with sound, directed like a trailer (not a logo fade, not a slideshow):
Story: a round screen was forced to wear a square UI → OrbitKit is built *for the circle* → shake it and it snows → spin, tap, play → "OrbitKit. Built for the circle."
Beats (each 0.8-2.2s per cinetic method, joins carry the watched object):
1. Cold open: dark, a square UI crammed into a circle, corners clipped — the problem, one line of type as an event.
2. Turn: the circle itself wipes/irises open into the real OrbitKit Home face (real screenshot).
3. Launcher spin: the ring of icons rotates and settles (real launcher screenshots, camera push-in).
4. Shake → snow falls inside the circle and settles on the rim (the signature move).
5. Fast hands-on montage: Listening → Thinking → Speaking (real screenshots, cut on the ring colour change).
6. Orbit Catch gameplay beat (real game screenshots, score ticking).
7. Colour themes snap: Classic → Pastel → Candy (real gallery/settings screenshots).
8. End card: OrbitKit wordmark on the circle, line "Built for the circle.", small credit "Made with Muse Ember 1.1 + cinetic". Music rings out, no hard cut to black.

## Tool under test
cinetic (https://github.com/Leonxlnx/cinetic, MIT), installed via `npx skills add Leonxlnx/cinetic` into the job workdir, Remotion kit as shipped. Ember must follow cinetic's own method: BRIEF/BEATS inside the film project, one world, frames.mjs sheet/strip/joins/motion/check tools, at least the kit's QA passes it can run in its step budget, licensed sound from its catalogue with CREDITS.md.

## Non-goals
- No posting anywhere, no GitHub push, no library filing — Rusty approves the exact version first.
- No new UI design for OrbitKit; the film uses the real emulator screenshots as the product.
- No AI-generated imagery, no stock photos of people, no fake device photos. The gadget face IS the product shot.
- No changes to ~/workspace/gadgets/orbitkit/ (read-only source of screenshots; copy assets into the job workdir).

## Scope (exact files)
- Ember workdir: ~/workspace/ember-limits/harness/work/orbitkit-cinetic-trailer/
- Ember may: install cinetic there, scaffold the Remotion film, copy the listed screenshots in, write film code, fetch cinetic-catalogue sound/music, render preview + master MP4.
- Ann delivers from: ~/workspace/ember-cinetic-orbitkit-trailer/ (brief, final MP4 copy, QA notes, stills).

## Frozen gate (Ann QA, personally, before anything is called ready)
1. MP4 exists, ffprobe: 1920x1080 (or cinetic master size), 28-40s, video + audio streams present.
2. Ann watches the full film end to end AND views a 36-frame sheet + join frames: no dead holds >2.2s, no empty/black frames, cuts land on beats, snow beat and spin beat are visibly real motion (frame-diff between adjacent frames in those beats >1%).
3. Type legible at phone size on the end card and beat lines; no clipped text.
4. Sound present, no clipping silence gaps except an intentional breath before the end hit; credits file lists every sound/music/logo source.
5. Zero tolerance: no logo-fade-only film, no static slideshow (if motion check shows stillness across a beat, FAIL and report honestly as a failed test).
6. QA line stated in the delivery message: what was watched, at what size, what failed.

## Stop condition
One Ember harness run, max_steps 60, effort high. If the lane is busy at launch time, wait — do not launch a duplicate. If the run fails twice on the same error, stop and report the test as failed with the error; no relaunch loops (Rusty, 2026-12-11).

## Approval point
Ann QA → deliver MP4 + stills in this chat → Rusty approves the exact version before any post, GitHub push, or reuse.
