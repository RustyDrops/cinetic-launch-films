# QA Evidence — OrbitKit Cinetic Launch Film

## v2 (the version Rusty approved, then asked for the text fix)
- `sheet-v2.png` — the 36-frame sheet from the fixed-pipeline build
  (fix4-sheet in the workdir). Face visible in 33/36 frames.
- Full-size frames viewed by Ann from the MP4 at 1, 3, 6, 9, 11, 15, 17,
  19.2, 20, 22, 23.2, 25, 26, 28, 31, 35, 36.5s.
- Numbers: see TOOLS.md, "Measured QA numbers".
- Weakest join (stated at delivery): the end-line transition at ~33.8s
  catches "Built for the..." mid-rise, briefly clipped.
- FAIL found at v2 review (Rusty): caption text overlapped the gadget UI
  on the left in the voice and game beats ("Answers." ran ~150px under
  the ring; "It even plays." touched the ring).

## Text fix (v3)
- Code change (Ann, in the workdir Film.tsx): text column left 150→120,
  box width 700→600; voice words 185px→130px; game line 110px→88px;
  score block shifted with the column. Nothing else changed.
- `fix5-f690-answers-clear.png` — frame 690 (Answers. at rest): text ends
  ~655px, ring starts ~775px, about 120px clear.
- `fix5-f800-plays-clear.png` — frame 800 (It even plays. at rest, score
  1,985): text ends ~640px, ring starts ~760px, about 120px clear.
- v3 master: rendered detached from the same project (first attempt died
  in a runtime restart, relaunched with an auto-copy wrapper; exit 0,
  master log -16.1 LUFS, true peak -3.2 dBTP). QA PASS by Ann on the
  final MP4, 2026-12-11:
  - Spec identical to v2: 1920x1080, 30fps, 37.000s, H.264 + AAC,
    11,353,669 bytes; loudness re-measured -16.31 LUFS, peak -3.25.
  - `sheet-v3.png` — 36-frame sheet tiled from the MP4 itself: product
    face in 33/36 frames (same as v2), all caption text clear of the UI.
  - Full-size MP4 frames viewed at 17s (snow), 20s (Thinking), 23.2s
    (Answers), 26.5s and 28s (plays / game over), 35s (end card): the
    two fixed beats now sit ~120px clear of the ring; everything else
    matches v2.
  - Phone-size check: Answers frame at 480px wide, text fully clear and
    readable.
  - Filed as `example-orbitkit/orbitkit-launch-film.mp4`.
  - APPROVED by Rusty 2026-12-11 as the final trailer (this exact v3
    version). Nothing posted; the Dec 12 post draft awaits its own
    separate approval.
