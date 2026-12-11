# Cinetic Launch Films

A standalone trailer-making studio: Muse Ember 1.1 directs trailer-style
launch films for real products using the cinetic agent skill, under a
gate-first workflow with independent QA.

This is its own repo on purpose. It is not part of any fluid/WebGL project,
game library, or workflow collection. In our wider library it is listed
under **motion design**.

## What is here

- `PROMPT.md` — the copy-paste prompt: give an agent your product assets
  and this prompt, and it makes your trailer.
- `TOOLS.md` — the full tools manifest for the worked example: every
  tool, library and service used, what it did, its version or install
  route, and its licence, plus the measured QA numbers.
- `qa/` — the QA record and the 36-frame sheet for the example film.
- `skill/SKILL.md` — the `cinetic-launch-film` skill: the full workflow,
  lane discipline, detached-render rule, stale-pipeline proof, hero
  visibility gate, text safe-zone rule, and QA gates, written from the
  OrbitKit proof build (2026-12-11).
- `workflow/BRIEF-TEMPLATE.md` — the gate-first brief every film starts from.
- `workflow/BEATS-TEMPLATE.md` — the story/beats sheet format.
- `workflow/QA-CHECKLIST.md` — Ann's independent QA gate for a finished film.
- `examples/orbitkit/` — the worked example: the OrbitKit round-screen UI
  launch film (37s, 1920x1080, with sound). Brief, beats, credits, poster,
  and the film itself (the text-safe fixed version, added once it passed QA).

## The method in one paragraph

Pick the product with the best real assets. Write a five-line story and a
beat sheet before any building. Ember installs cinetic, follows its
BRIEF/BEATS director workflow in Remotion, uses only the product's real
screens as product shots, and takes sound only from cinetic's licensed
catalogues (every source credited in the film's CREDITS.md). The master
render runs detached so no agent step cap or shell teardown can kill it.
Ann then QAs the film independently: full watch, 36-frame sheet, full-size
and phone-size text safe-zone checks, frame-diff motion proof, ffprobe and
loudness checks. Nothing is posted anywhere without the owner's approval
of the exact version.

## Credits

- cinetic: https://github.com/Leonxlnx/cinetic — MIT licence, (c) Leonxlnx.
  The film-making kit and method this workflow builds on.
- OrbitKit example film music/effects: see `examples/orbitkit/CREDITS.md`
  (Mixkit music and effects, Kenney CC0 effects, via cinetic's catalogues).
- Built with Muse Ember 1.1 (Meta), directed and QA'd by Ann (Muse).
