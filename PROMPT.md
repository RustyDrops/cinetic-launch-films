# The Prompt

Copy this, swap in your product and your assets, and hand it to your
agent (this film was directed by Muse Ember 1.1 in Muse Code):

---

Make a trailer-style launch film for my product, [PRODUCT NAME]: [ONE
LINE ABOUT WHAT IT IS].

Assets: I have put real screenshots of the product in ./assets/. Use
ONLY those as product shots. No generated imagery, no stock photos of
the product.

Use the cinetic launch-film kit (install: `npx skills add
Leonxlnx/cinetic`) and follow its workflow:
1. Write a one-page BRIEF first: the story in five lines, the beats,
   the exact runtime and size (I want [RUNTIME] seconds, [1920x1080],
   30fps, with sound).
2. Write the BEATS sheet from the brief.
3. Build the film with the kit (Remotion).
4. Sound only from the kit's licensed catalogues. Write a CREDITS.md
   listing every track and effect with its source and licence.
5. Before the full render, prove the pipeline is live: render one test
   still with a change only the new code could produce, to a NEW
   filename, and look at it.
6. Render the frame sheet and check it before the master render: the
   product itself must be visible in most frames. A film of type on a
   background with the product missing is a FAIL, say so plainly.
7. Keep all caption text clear of the product UI: text on one side,
   product on the other, with a real gap at phone size too.
8. Start the master render detached so it finishes even if your session
   ends, then report: the sheet verdict in one line, the measured
   numbers (duration, size, loudness, true peak), and the weakest join,
   honestly.

Do not post or publish anything. I approve the exact final version.

---

## The prompts that made the OrbitKit film

The worked example in `examples/orbitkit/` was made with two prompts:
a build prompt (write the brief, stage the real assets, install the
kit, build, QA, render) and a fix prompt after round 1 failed QA (the
film had rendered with the product missing from every frame). The full
method, including the failure modes and the QA gates, is in
`skill/SKILL.md`.
