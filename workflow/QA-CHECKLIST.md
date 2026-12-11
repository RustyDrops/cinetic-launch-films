# QA Checklist — Cinetic Launch Film

Run by Ann, independently, on the FINAL render. A maker's "QA passed" is
not QA. Anything unverifiable is labelled UNCHECKED DRAFT, never ready.

## Before the film
- [ ] Pipeline-live proof was done: one unmistakable test change rendered
      to a fresh filename and LOOKED at (stale-pipeline lesson).
- [ ] Hero visibility counted on the first sheet: product visible in most
      of 36 frames, at hero size.

## The film itself
- [ ] Watched end to end, full duration, no skipping.
- [ ] ffprobe: resolution, fps, duration in the brief's range, video +
      audio streams present.
- [ ] 36-frame sheet viewed: no dead holds over 2.2s, no empty/black
      frames (beyond an intentional opening frame), no clipped type.
- [ ] Full-size frames viewed at every beat, including every join.
- [ ] Text safe zones: no caption/beat text overlaps the product UI at any
      beat, measured against the hero's largest/nearest approach, with a
      real margin. Left side checked especially. Repeated at phone size.
- [ ] Motion proof: frame-diff inside each action beat (spin/shake/play)
      shows real change; a still beat is a FAIL.
- [ ] Sound: loudness and true peak measured (about -16 LUFS, peak no
      hotter than -1.5 dBTP); no accidental silence; effects land on
      their picture events.
- [ ] CREDITS.md lists every music/effect with source URL and licence.
- [ ] Weakest join named honestly in the delivery message.

## Delivery
- [ ] MP4 + one poster still delivered in chat (never a public link).
- [ ] Credits and tools stated correctly: licensed catalogue music via
      cinetic (not "original synth"); Ember 1.1 + cinetic/Remotion +
      real product assets + ffmpeg QA.
- [ ] Nothing posted or pushed; owner approves the exact version first.
