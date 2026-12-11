# Cinetic Launch Film — Ember makes a trailer-style launch film with the cinetic kit

Created 2026-12-11 (Rusty's call, after the OrbitKit proof below):
when a real product needs a launch film that feels directed, not assembled,
Ember 1.1 builds it with the cinetic agent skill instead of a hand-rolled
slideshow or a screen capture.

Working proof: OrbitKit launch film, `~/workspace/ember-cinetic-orbitkit-trailer/`
(37s, 1920x1080, with sound). Round 1 rendered a film of pure type with the
product missing in every frame and Ember did not catch it; the fix round,
pointed at that exact failure, proved the pipeline, fixed it, and delivered.
Rusty, watching v2: "This is amazing." Both rounds' lessons are baked in below.

## The tool
- cinetic (https://github.com/Leonxlnx/cinetic), MIT licence, (c) Leonxlnx.
  An agent skill that makes a coding agent *direct* a short film in Remotion:
  a director's method (story, concept, beats, joins that carry the watched
  object), a motion library, a Remotion kit, licensed sound/music catalogues,
  and measurement tools (`frames.mjs` sheet / strip / joins / motion / check).
- Install into the job workdir: `npx skills add Leonxlnx/cinetic`
  (documented fallback: git clone the repo and copy `skills/cinetic` into
  `.claude/skills/cinetic`). Credit cinetic in the film project's CREDITS.md.
  This skill is our workflow *around* cinetic; it does not copy cinetic's
  content. Follow cinetic's own SKILL.md for the film-making method itself.
- Sound rule: music and effects come ONLY from cinetic's licensed catalogues
  (e.g. Mixkit music/SFX, Kenney CC0), fetched by its `sfx.mjs`, placed on
  frames, mastered by its audio pass (OrbitKit master: -16.1 LUFS), and every
  source + licence is written into CREDITS.md as part of the job. Never claim
  the music is an original synth track; it is licensed catalogue music.

## When to use
- Trailer-style launch films, teasers, and update videos for a REAL product
  with real assets: screenshots, a working UI/emulator, product photos the
  owner supplied. The product, really used, is the film.
- NOT for products with no real visuals yet (a logo fade is not a film),
  live-action, or real people.

## Hard rules
- Real product assets only. No AI-generated imagery, no invented UI, no fake
  device photos. If the product's screens exist, they ARE the product shots.
- Gate-first: a one-page BRIEF.md before building (goal, non-goals, exact
  scope/files, frozen QA gate, stop condition, approval point).
- Nothing is posted, pushed to GitHub, or filed to a library. Rusty approves
  the exact final MP4 first, always.
- One run per authorization. A fix round needs its own authorization and a
  named failure; no relaunch loops.

## Workflow
1. BRIEF (Ann): pick the product with the best real assets on disk. Write the
   story in five lines (problem, turn, signature move, proof montage, payoff
   line), the beats (a new beat every 0.8-2.2s inside sections, 30-40s total
   for a launch film), palette as exact hexes, type direction, composition
   numbers (hero size as % of frame), and the negative list (no logo fade, no
   crossfade slideshow, no tiny product in a void, no dead holds over 2.2s).
   Stage the real assets into the harness workdir; the source project the
   assets came from stays read-only.
2. PROMPT (Ann): one inline Ember prompt, nothing the build depends on living
   outside it: install + read cinetic first and report the install route;
   follow its BRIEF/BEATS workflow; the story, beats, palette, negative list;
   the QA and finish-report duties below, stated as orders, not hopes.
3. LANE DISCIPLINE (before any launch): check the harness lane is free
   (`ps aux | grep agent.py`); the proven cap is 2 parallel Lane A jobs.
   Queue and wait for a real slot; launch exactly once; never a duplicate.
4. DETACHED RENDER RULE: a full Remotion master render can outlast the
   agent's step budget (OrbitKit: the render took ~25 min while Ember burned
   steps 44-60 sleep-polling it and hit the cap with no finish call). So:
   Ember launches the master render DETACHED (`setsid nohup ... &`, output
   to a log file) and finishes her report with the render's log path and
   expected output path instead of polling it. The same applies to the
   harness run itself: launch agent.py detached so a wrapper shell's
   SIGTERM cannot kill it mid-run (that is what killed OrbitKit round 1 at
   step 51). Whoever launches monitors the render by its log/file, in
   separate short checks.
5. STALE-PIPELINE PROOF (the round-1 lesson, mandatory early): renders can
   silently be stale (old bundle, stuck Chromium, wrong composition) while
   looking like progress. Before building further, Ember makes ONE
   unmistakable test change, renders a single still to a FRESH filename, and
   LOOKS at it. If the change is not visible, the pipeline is stale: stop and
   fix the pipeline (caches, leftover browser processes, which composition
   is being rendered) before any more film work. A debug element that does
   not appear in its own frame is proof of staleness, not a styling bug.
6. HERO VISIBILITY GATE (the other round-1 lesson): after the first sheet,
   Ember counts: the product face / hero asset must be VISIBLE in most of
   the 36 sheet frames, at hero size. A film of beautiful type with no
   product in it is an automatic FAIL, however good the type is. She states
   the count in her finish summary.
7. TEXT SAFE-ZONE RULE (Rusty's catch on OrbitKit v2, 2026-12-11): caption /
   beat text never overlaps the product UI. Measure against the face's
   closest approach, not its resting position: the hero grows, spins, and
   pulses, so use the largest size and nearest edge it ever reaches, then
   keep a real margin (OrbitKit fix: text column moved to left:120, box
   width 600, the big single words cut 185px to 130px, giving ~120px clear
   of the ring). Check the left side especially, at full size AND phone
   size, on stills from the FINAL render, not the preview.
8. SOUND: pick music + effects from cinetic's catalogues per its sound
   design method, place them on the exact frames of their picture events,
   write CREDITS.md (title, source URL, licence for every track/effect),
   and let the master pass set loudness (about -16 LUFS).
9. FINISH REPORT (Ember, mandatory — her self-QA is the weak link, both
   rounds proved it): install route used; BRIEF/BEATS written; which of
   sheet / strip / joins / motion / check actually ran, with key outputs;
   the hero-visibility count; the root cause of anything that went wrong,
   with evidence; ffprobe of the master (duration, size, streams, audio
   present); file list with sizes; anything unverified, named as such.
   A run that ends without this report is recorded as failed even if an
   MP4 exists (OrbitKit fix round: step cap, summary null, MP4 saved only
   by its detached render).

## Ann's QA gate (independent, before anything is called ready)
- Watch the finished MP4 end to end; do not pass it on Ember's say-so.
- View the 36-frame sheet AND full-size frames from the final MP4 at every
  beat, especially the signature beat and every text-over-product beat.
- Text safe-zone check at full size and phone size: no caption touches the
  product UI anywhere, left side included.
- Motion proof: frame-diff two frames inside each action beat (spin, shake,
  gameplay); adjacent-frame change must be real (OrbitKit: 29% opening,
  13% spin, 5.5% snow). A stillness failure is a FAIL, not a caveat.
- Spec check: ffprobe duration / resolution / fps / audio stream; loudness
  and true peak measured (target about -16 LUFS, peak no hotter than -1.5).
- Name the weakest join honestly in the delivery message.
- Delivery: MP4 + one poster still in chat, credits stated correctly
  (licensed catalogue music/effects via cinetic, never "original synth"),
  tools stated correctly (Ember 1.1 + cinetic/Remotion + the product's real
  assets + ffmpeg QA). Wait for Rusty's approval of the exact version.

## When the agent run dies near the end (Starfall test 2, 2026-12-11)
- A run can end with the harness saying "done" while its summary is an
  API error (Google 429 RESOURCE_EXHAUSTED at step 57 of 58). Always
  read the summary, not just the status: an error summary means the run
  failed wherever it stopped, even with the project 95% built.
- If the composition, sound design and credits are complete in the
  project and only the master render is missing, the render is a
  mechanical step: Ann can run `frames.mjs final` detached herself
  (with the copy-on-success wrapper) and QA the result. State plainly
  in the delivery that the render was completed this way; the design
  is still the agent's.
- frames.mjs sheet can hang in some environments; the direct Remotion
  CLI (bundle + renderStill per frame, one bundle for all stills) is
  the proven workaround for sheets.

## Pitfalls (all hit on the proof build)
- Stale renders that look like progress (see rule 5). Fresh filenames for
  every proof render; an overwritten path also shows the user the cached
  old image in chat.
- Ember sleep-polling a long render until her step cap kills the run with
  the film 95% done (see rule 4).
- Type sized for the poster's resting layout overlapping the hero at its
  largest/pulsing size (see rule 7). Long single words are the worst
  offenders ("Answers." at 185px ran 150px under the ring).
- The screenshots' own white/square corners showing before the circular
  clip is applied; clip every product shot to its real shape from frame 1.
- Local Remotion renders on this VM are slow (about 25 min for 37s at
  1080p, concurrency 2, CINETIC_GL=swangle). Budget for it; never start a
  second render because the first looks quiet — check its log and the
  growing raw file instead.
