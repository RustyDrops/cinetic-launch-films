# Tools Manifest — OrbitKit Cinetic Launch Film (2026-12-11)

Everything used to make the film, what each thing did, its version or
install route, and its licence. Hosted models and system binaries cannot
live in this repo; this manifest is their record. Nothing used is unlisted.

## Direction and build
| Tool | What it did | Version / route | Licence / terms |
|---|---|---|---|
| Muse Ember 1.1 (`muse-ember-1.1`) | Director/builder: installed cinetic, wrote BRIEF/BEATS, wrote the film code, ran the QA tools, launched the master render | Via a local agent harness (file/bash/screenshot tools in a workdir), effort high, 60-step cap per run | Meta partner model; free promo window through Dec 15, 2026 per Meta's launch list, per-call billing unverified |
| Muse (Ann, Muse Wonder) | Art direction, briefs, both Ember prompts, the text-overlap diagnosis and code fix, independent QA, delivery | Muse, this workspace | Meta Muse |
| Ember agent harness (local) | Agent loop giving Ember file/bash/screenshot tools in the workdir; lane discipline (max 2 parallel Lane A jobs) shaped both runs | Local Python harness | Our own tooling |

## The film kit
| Tool | What it did | Version / route | Licence |
|---|---|---|---|
| cinetic | The launch-film method and kit: BRIEF/BEATS director workflow, Remotion kit (motion/type/camera/UI/sound), `frames.mjs` (sheet, still, strip, joins, motion, check, final), `sfx.mjs` sound/music catalogues | Installed by Ember via `npx skills add Leonxlnx/cinetic`; pinned in `project/skills-lock.json`: source Leonxlnx/cinetic, commit `95252313ff821e8c450455e13bdf013acb557369`; kit stamp in `project/cinetic-kit.json`: version `5b945a01ed71`, 2026-12-11 | MIT, (c) Leonxlnx |
| Remotion | The film itself: frame-driven React composition (`project/Film.tsx`), rendering and audio mastering | 4.0.545 (`@remotion/cli` 4.0.545, React 19.3.1, TypeScript 5.9.3; full tree in `project/package.json` + `package-lock.json`) | Remotion licence (free for individuals and companies up to 3 people) |
| Chromium headless shell | Remotion's render browser; `CINETIC_GL=swangle` (CPU GL) on this VM | Bundled by Remotion under `node_modules/.remotion/chrome-headless-shell/linux64` | BSD-style Chromium licence |
| Node.js | Ran the kit scripts and the render | v24.22.1 (system) | MIT |

## Product assets (the shots)
| Asset | What it is | Route |
|---|---|---|
| 34 OrbitKit screenshots | Every product shot in the film: home, launcher pages + spun state, listening/thinking/speaking, notifications, clock, battery, timers, music, settings (bright/volume/colour), widgets, reply, idle, link, done, gallery (classic/pastel/candy), icon detail, Orbit Catch (start/mid/over) | Real captures from the OrbitKit emulator QA set, staged into the build workdir and copied into the film project's `public/assets/`. Our own product; no stock, no generated imagery |

## Sound (all licensed, all credited in `example-orbitkit/CREDITS.md`)
| Track / effect | Source | Licence |
|---|---|---|
| Music: "Before the Dawn" by Eugenio Mininni | Mixkit free stock music, via cinetic's `sfx.mjs` catalogue | Mixkit Music Free Licence |
| Effect: "Paper quick slice" (mixkit-2384) | Mixkit free SFX, via cinetic's catalogue | Mixkit SFX Free Licence |
| Effect: "Light impact on the ground" (mixkit-2070) | Mixkit free SFX | Mixkit SFX Free Licence |
| Effect: "Modern technology select" click (mixkit-3124) | Mixkit free SFX | Mixkit SFX Free Licence |
| Effect: "RPG Audio: cloth1" (kenney-rpg-cloth1) | Kenney RPG sound effects via OpenGameArt, via cinetic's catalogue | CC0 |
| Audio mastering | cinetic's master pass set the final loudness: -16.1 LUFS, true peak -3.2 dBTP (measured again in QA) | Part of the cinetic kit (MIT) |

## QA and verification
| Tool | What it did | Version / route |
|---|---|---|
| `frames.mjs` sheet / still / check (cinetic) | 36-frame sheets and full-size proof stills Ember and Ann both judged; the stale-pipeline proof stills (fix2/fix3 series) and the text-fix proofs (fix5 series, copies in `qa/`) | Part of the cinetic install above |
| ffmpeg / ffprobe | Ann's independent QA: ffprobe spec check, frame extraction at every beat, frame-diff motion proof, loudness measurement; also the film's mux/master steps inside cinetic's final pass | ffmpeg 8.1.2 (system) |
| Python + Pillow + NumPy (local) | Ann's frame-difference numbers (mean abs diff / % pixels changed per beat pair) | Local Python 3.12 environment |

## Measured QA numbers (Ann, on the v2 master)
- Spec: 1920x1080, 30fps, 37.000s, H.264 + AAC, 13,713,198 bytes.
- Loudness: -16.31 LUFS integrated, true peak -3.25 dBTP (loudnorm analysis).
- Frame-diff (% pixels changed >10, grayscale): opening turn 29.0%, launcher
  spin 13.0%, snow beat 5.5%, end-card hold 1.9% (settled, by design).
- Hero visibility: product face present in 33 of 36 sheet frames (absent
  only in the opening square-UI gag frames, where the gag IS the subject).
