---
name: illustrated-explainer-kit
description: >
  Build a Vox Disaster Series episode (about 30 seconds, vertical
  1080x1920) in ANY of the 11 tested animation styles — Vox v3, Paper
  Cutout, Paint Doodle, Flat Vector Explainer, Watercolor Story,
  Textured Stickman, Flat Vector Story, Flat Vector Code, ZackD Films,
  Pixel Art, or Iffy Atlas — from one shared code-drawn base spec.
  Pick the style with the picker guide, build Day 1 first, verify it
  by eye, and only then build Days 2–10. Every frame is code —
  publishable WITHOUT an AI label (Watercolor is the one flagged
  exception — see its section). Use when someone says "make a
  Vox-style video", "explainer video about...", or wants a
  documentary-style motion graphic for YouTube Shorts / Reels /
  TikTok without After Effects or a video generator.
license: MIT
metadata:
  author: Nebula Audio USA
  version: "1.0.0"
  category: video
---

# Illustrated Explainer Kit — all 11 animation styles, one skill

One skill for the whole Vox Disaster Series style library. Eleven
styles were tested on the same Day 1 story (NYC Earthquake, 9 shots,
~32.4 s, same facts and narration), and this skill carries all of
them: the shared base spec they all build on, the hard figure rules
that apply to every one of them, a picker guide for choosing between
them, and a full spec section per style — palette, figures, text,
motion, pipeline quirks, provenance and known failure modes.

**Source:** this skill merges the 11 single-style skills built
Nov 28–30, 2026 — `vox-v3`, `paper-cutout-animation`,
`paint-doodle-animation`, `flat-vector-explainer`,
`watercolor-story-animation`, `textured-stickman`,
`flat-vector-story`, `flat-vector-code`, `zackd-films`,
`pixel-art-animation`, `iffy-atlas-map-explainer` — each v1.0.0,
each verified against its own Day 1 test build. Nothing was
summarised away: each style section below keeps that style's
distinctive details (hex codes, motion numbers, pipeline steps,
failure modes) so a build in any one style can be done from this
file alone.

## The 11 styles at a glance

| # | Style | Arena rank | Status Nov 30, 2026 |
|---|---|---|---|
| 1 | Flat Vector Explainer | 1 (winner, 59–54) | Series house style; 10-day rebuild done Nov 28–29; full redraw ordered Nov 30 (see Figure Rules) |
| 2 | Flat Vector Code | 2 | Closest runner-up; use when a brief needs maximum motion |
| 3 | Watercolor Story | 3 | Stills are AI-generated — label question UNRESOLVED, flag before publishing |
| 4 | Flat Vector Story | 4 | Quiet diagram-led style; Syed: "I still don't like it much" — use only when asked for by name; Day 2 Aftershocks building Nov 30 |
| 5 | Vox v3 | 5 | Richer code-drawn Vox; smooth sine calm motion |
| 6 | Paper Cutout | 6 | Warm paper diorama; known freeze weakness — check motion first |
| 7 | Paint Doodle | 7 | Hand-drawn rough.js doodles; never freezes; Syed: "a lot better" |
| 8 | Textured Stickman | 8 | Small stick figure, serious tone; last place but finished and publishable |
| 9 | ZackD Films | — (tested after Arena) | REJECTED by Syed Nov 30 — OUT for the Vox series; Days 2–10 on hold |
| 10 | Pixel Art | — (tested after Arena) | Day 1 test DONE Nov 30, 9/9 verified; picked by Syed after the ZackD rejection |
| 11 | Iffy Atlas | — (tested after Arena) | Day 1 test DONE Nov 30, 9/9 verified; map-stage style; DROP fix pending |

## Shared base spec (applies to every style)

- **Format:** one self-contained HTML file (inline CSS + JS, no
  external fonts, images or libraries, nothing loaded from the
  internet), rendered to vertical **1080x1920 MP4, ~30–32 s
  (Day 1: 32.4 s, 778 frames at 24 fps), H.264 video + AAC audio**.
- **Structure:** 9 shots. Shot 1 is the question itself. Every shot
  answers something the line before it said. The last shot is the
  takeaway, in five words or fewer. Hard cuts between shots on the
  narration beat; no dissolves (Iffy Atlas also uses hard cuts;
  ZackD/Pixel Art the same).
- **Seekable page:** the page exposes `window.seek(t)` so the
  renderer can step through time. All animation is a pure function
  of `t` — no wall-clock timers, no randomness per frame.
- **Narration:** reuse the existing narration mix for the day — do
  NOT re-record, and do NOT include any audio file in this skill.
  Day 1 mix: Helio `avocado_v2:MAI_03`, 32.4 s (from
  `day-01-nyc-earthquake-explainer/mix.wav`).
- **Render** with the shared renderer (the one tool path this skill
  names):
  ```bash
  node ~/workspace/custom-skills/mma-animation/scripts/vox-render.mjs index.html \
    --out day1-vertical.mp4 --w 1080 --h 1920 --fps 24 --dur 32.4
  ```
  The renderer respects a cooperative 2-slot queue
  (`~/.mma-render-queue`, max 2). Never pkill render processes; a
  busy queue waits politely. If a render is killed (e.g. by a
  restart), re-run — it resumes from surviving frames and finishes
  778/778.
- **Mux** the silent render with the narration mix:
  ```bash
  ffmpeg -i day1-vertical-silent.mp4 -i mix.wav -c:v copy -c:a aac -shortest day1-vertical.mp4
  ```
  The final file is H.264 + AAC. A silent MP4 is an intermediate,
  not the deliverable.
- **Publishable WITHOUT an AI label.** No AI stills, no LTX / Qwen /
  Flow frames, nothing photoreal. Every visual is code-drawn in the
  HTML file — except Watercolor Story, whose stills are generated
  (see its section: label question unresolved, flag before
  publishing). If a visual cannot be drawn in code, redraw the
  shot — never substitute a generated image.
- **Real visuals every shot.** Text only as short headlines. A shot
  with only text on a background is a failed shot.
- **Complete object in frame when the narration names it.** If the
  narration says "table", "wires" or "stairs", that object is whole
  and visible in that shot.
- **Full-height frame.** Fill the whole 1080x1920 frame; no dead
  band at the top or bottom.
- **Opening pop-in must fire.** The first headline's slot-machine
  pop-in appears on frame one — verify it in the final MP4 frame by
  frame, never assume it from the HTML.
- **Facts first.** Every name, date and number on screen is typed
  exactly as given in the fact list, each with a source (Ready.gov /
  CDC for survival guidance). Add nothing not given. Say "looks
  like", never "is", when the research only shows a similarity.
  Never invent a fact, a date, a quote, or a place name.

## FIGURE RULES — hard rules, all styles, read first (Syed's corrections, Nov 30)

These rules override any older "PASS" note in the source skills.
Earlier builds were marked as passing DROP / COVER / HOLD ON on a
checklist (cap present, face present, hands present, feet present).
That checklist was wrong. **A figure is judged by its silhouette at
a glance, not by a checklist.** On Nov 30 Syed flagged the DROP and
COVER shots on the Flat Vector Explainer rebuild itself: DROP read
as a table, COVER read as a tank — and the same failure had already
appeared in Paint Doodle ("looks like a strange table, not a
person") and Iffy Atlas ("awful"). If a figure reads as furniture
or a tank at a glance, it FAILS — fix and re-render, do not report
it as passing.

### DROP — a real person on hands and knees

- **Three-quarter view toward camera, NOT pure side-on.** Pure
  side-on is what makes a crawling person read as furniture.
- **Arched back, head dropped BELOW the shoulders**, looking down
  at the floor, hips lower than shoulders. No straight horizontal
  body rectangle.
- **Limbs distinct from each other.** Skin arms bent at the elbow,
  flat hands with visible fingers on the floor. Legs bent, knees
  and feet on the floor. No four identical straight pillars.
- **Head joined to the torso** — never a detached circle floating
  at the end of a bar. A round face with hair and a visible eye,
  clearly separated from the torso.
- **Torso short and angled**, not a long horizontal slab.
- **Figure large (≥40% of frame height in Pixel Art; large in
  every style)**, hands and knees sitting ON a floor line with a
  shadow under them, plus a down arrow showing the drop from
  standing to kneeling.
- **Check at thumbnail size.** The silhouette must read as
  "person on hands and knees" in a 1-second glance at thumbnail
  size. If it does not, redraw it — do not tweak line widths and
  hope.
- What the failures looked like (do not repeat): a long horizontal
  navy capsule with a red stripe (a tabletop) on three straight
  navy pillars (table legs), a detached circle head floating off
  the end, and a dark bent wedge for an arm that reads as a fourth
  leg.

### COVER — the whole table is the hero, the person is readable underneath

- The tabletop is fully in frame, top to legs to floor; the table
  itself is the hero, the person clearly secondary to it.
- The person underneath has **distinct parts**: head with face
  and cap, torso, arms with hands on the floor, legs with knees —
  each part separate and readable. **Never a single dark blob.**
  A single dark lump under the table reads as a tank, not a person.
- Do not centre the body instead of the table (the Paper Cutout
  and Paint Doodle Day 1 builds both made this mistake).

### HOLD ON — just two hands on one real table leg

- Two hands gripping a real table leg. Real fingered hands:
  palms with knuckle lines, separate finger capsules wrapping a
  leg edge, thumbs on the opposite edge. No giant abstract shapes,
  no giant letters, no extra figures.
- The whole leg is visible, tabletop to floor; the tabletop edge
  is in frame.

### The shared figure model

- The same person throughout a video: skin head, red cap, navy
  top with red stripe — so the viewer follows one person through
  the whole story. (Pixel Art and Iffy Atlas use the same red-cap
  figure as a sprite / chibi token; Textured Stickman uses its own
  fixed character sheet instead — black cap, olive smock.)
- Figures must read as people at a glance: head, torso, arms with
  hands, legs with feet. Never a silhouette, never a capsule,
  never a blob.

## Style-picker guide — how to choose between the 11

Ask these questions in order:

1. **Is it the Vox Disaster Series itself?** Default to **Flat
   Vector Explainer** (Arena winner, house style, 10-day rebuild
   already done in it). It is also the style Syed called "the only
   one that looks pretty good" on Nov 30 after watching all 11.
2. **Does the brief need maximum energy / constant motion?**
   **Flat Vector Code** — camera drifting on every shot, something
   animating ~75% of the time, 9.7–58.9% pixel change per 0.5 s
   window. If a shot ever sits still, it is wrong for Code.
3. **Does the brief need the quietest, most diagram-led telling?**
   **Flat Vector Story** — muted palette, diagram props (calendar,
   data card, measurement arrow) doing the explaining, slowest
   camera. If it feels busy, it is wrong. Note Syed's verdict:
   "I still don't like it much" — use only when he asks for it
   by name.
4. **Does it need a warm handmade paper feel?** **Paper Cutout**
   — kraft, fluting, 3 depth layers, tape strips. First check is
   motion: the Day 1 test had 7 frozen intervals; every shot must
   have a continuously moving element for its full duration.
5. **Does it need a hand-drawn white-page doodle feel?**
   **Paint Doodle** — rough.js, thick black outlines, white
   backgrounds, drift-and-breathe motion. Never freezes; Syed:
   "a lot better". DROP must be redrawn per the Figure Rules.
6. **Does it need the richest documentary Vox look?** **Vox v3**
   — extra buildings, labelled maps, street and room detail,
   trace annotations, smooth sine calm motion (~2.4% pixel
   change per 0.08 s). No camera moves; the drawing moves.
7. **Does it need a painted storybook look?** **Watercolor Story**
   — loose washes on cold-press paper. WARNING: stills are
   AI-generated; the AI-label question is unresolved. Flag it and
   get a decision before publishing; never claim it is label-free.
   Also: S5 COVER breaks the rule as tested (tabletop out of
   frame) — do not ship it as-is.
8. **Does it need a small, serious stick-figure instructor?**
   **Textured Stickman** — one fixed character sheet (round cream
   head, dot eyes, black cap, olive smock, thick outlines),
   muted palette, serious tone, no gags. Ranked last in the Arena
   but finished and publishable. Render is slow (~70 min for
   Day 1 under load) — budget accordingly.
9. **Does it need a game?** **Pixel Art** — retro 8-bit/16-bit,
   low-res canvas (~135x240) upscaled pixelated, ~12-colour
   palette, stepped 12 fps sprite over a smoothly scrolling
   background, game HUD (DAY 1 bar, counter, 3 pixel hearts).
   Sprite ≥40% of frame height. No coin/power-up gags on
   DROP/COVER/HOLD ON. Playful tone is the wrong fit for a
   survival lesson unless Syed asks for it.
10. **Does it need the map as the stage?** **Iffy Atlas** — flat
    stylised map full-bleed, heavy-outlined chibi tokens, ONE
    repeated diagram, huge kinetic captions (yellow key word,
    white rest, black outline), numbers as placards/pills.
    Terrain must be flat and stylised in code — the reference's
    photographic satellite texture cannot be copied; do not fake
    it with a photo or AI frame.
11. **Does it need soft 3D clay characters?** **ZackD Films** —
    warm brown-to-tan radial gradient, drifting bokeh, no
    outlines on clay figures, slow push-in. **Do NOT use for the
    Vox series: Syed rejected the Day 1 test Nov 30 and asked
    for the design to be changed completely. Days 2–10 are on
    hold.** Use only for other character-driven explainers when
    explicitly asked for ZackD by name — and never push it toward
    photorealism, or it breaks the no-AI-label rule.

**When in doubt:** Flat Vector Explainer. It won the Arena, it is
the house style, and it is the one Syed picked as the best-looking
of the eleven.

## Day-1-first rule

Build Day 1 first, verify it by eye from the final MP4, and only
then build Days 2–10 in that style. Days 2–10 in a test style
build ONLY if Syed picks that style after watching Day 1. This
rule was set after the original Vox drawings were rejected and the
series paused pending a style pick — do not build a full run in a
style Syed has not picked.

## Arena ranking (Nov 28, 2026, full bracket, 8 styles)

Final verdict, posted Nov 28 ~17:09 CST: **Flat Vector Explainer
(champion a016) beat Flat Vector Code (a015) 59–54.** Full ranking:
1 Flat Vector Explainer, 2 Flat Vector Code, 3 Watercolor Story,
4 Flat Vector Story, 5 Vox v3, 6 Paper Cutout, 7 Paint Doodle,
8 Textured Stickman. Narrow win, ~55/45 over Flat Vector Code;
the edge was warmth, glow, and calmer motion. Why it won:
code-built (no AI-label question), never freezes (0 frozen
seconds), closest to the Kurzgesagt look Syed loves — deep navy,
glowing amber sun, cream skyline, big legible headlines, gentle
drift. Interim Arena (2 styles): Paint Doodle beat Paper Cutout
96–91 — the richer still image, but the picture kept stopping.

Caveats recorded with the verdict: Watercolor breaks the COVER
rule outright (tabletop out of frame) and its label risk is
unresolved (flag, not disqualify); no version except Watercolor
and Flat Vector Story had a DROP that read as a person; the
opening headline pop-in did not fire cleanly in some versions;
the end card does resolve fully in the winner, so do not "fix" it.
Open gap from the verdict: Days 1–5 are five consecutive
earthquake days with no distinctness plan in the Arena itself —
the 10-day rebuild plan (REBUILD-PLAN.md) closed that gap before
building Days 2–10.

---

# Style 1 — Flat Vector Explainer (Arena winner, series house style)

Deep-navy flat-vector scenes, glowing amber sun, cream skyline,
huge bold-sans headlines, calm continuous drift. Closest to the
Kurzgesagt look Syed loves — deep navy, glowing amber sun, cream
skyline, big legible headlines, gentle drift — copying the
**technique, not the identity**: no bird mascot, no logo, no exact
Kurzgesagt compositions.

**Provenance:** Arena winner Nov 28 (59–54, champion a016, rank 1
of 8). The 10-day earthquake rebuild was done in this style
(Nov 28–29, 2026): all 10 days, vertical 1080x1920, ~30–32 s each,
ffprobe-verified. **Nov 30 update:** Syed flagged the rebuild's
DROP and COVER shots as still failing the Figure Rules (DROP reads
as a table, COVER as a tank) and ordered a full redraw of Day 1
with every figure redrawn to read as a real person (not
photorealistic) — building as `explainer-v2`, existing rebuild
untouched until he approves it. Do not present the old rebuild's
DROP/COVER as passing.

## Palette (hex codes measured from the Day 1 build file)

| Role | Hex | Notes |
|---|---|---|
| Deep navy (ground) | `#14213D` | Primary dark; never pure black |
| Navy gradient stops | `#24466E`, `#1B3355`, `#101C33` | Radial navy ground, glow top → darker bottom |
| Signal red | `#B8312A` | Pills, accents, danger |
| Warm cream | `#F1E6D0` | Cream backgrounds |
| Paper | `#FBF7EE` | Paper/card backgrounds (`#FFFDF6` highlight, `#F3EAD6` / `#E8D9BC` deep stops) |
| Amber yellow | `#F2C230` | Sun, highlights, series tag |
| Teal accent | `#2EC4B6` | Secondary glow only, sparing |
| Muted gold | `#A68B2E` | Minor fill-step tone |

Measured: pure black **0.00%** in the Day 1 test — dark areas are
deep navy, never black. Flatness **~80%** (real explainer reference:
~80–81% flat — NOT 100% flat). The remaining ~20% is soft radial
glows (sun/lamp), subtle gradients, soft shadows, and paper grain.
Copies that came out 93–99% flat looked wrong: flat, but dead.

## Line work and shapes

- Solid flat fills, thin-to-medium outlines. No halftone dots, no
  fringe edges, no torn-paper clip-paths — those are Vox markers,
  removed here.
- Rounded soft-shadow cards (`border-radius:28px`, soft layered
  shadow) instead of torn paper.
- Soft radial glow overlays per shot: amber sun glow (`#F2C230`,
  fading out) and a faint teal glow (`#2EC4B6`) at low opacity.
- Faint grid overlay (72 px, ~6–7% opacity) on light and dark
  grounds.
- Paper grain: SVG turbulence noise overlay, `opacity:.05`,
  `mix-blend-mode:multiply`. Soft vignette (transparent to ~22%
  navy). Dust motes / floating dots in amber at low opacity.

## Characters

Real people, drawn as flat-vector figures with a face, hands, and
feet. The model figure is the capped figure from Flat Vector Story:
face, red cap, hands, feet. Never a silhouette, never a capsule,
never a blob. DROP / COVER / HOLD ON per the Figure Rules above —
the rebuild's earlier fixes (DROP redrawn from the capped figure,
HOLD ON redrawn with real fingered hands and the giant abstract
navy T killed, COVER blob fixed, dead navy band removed, opening
slot pop-in fixed) are the baseline, and the Nov 30 full redraw
goes further: every figure redrawn to the Figure Rules.

## Text

- Headlines huge, bold, condensed sans (Arial Narrow /
  HelveticaNeue-CondensedBold / Franklin Gothic Medium, weight 900),
  white on navy or navy on cream, amber (`#F2C230`) for the key
  phrase. **No serif italics.**
- Small neutral series tag, top right: pill, amber background,
  navy text, e.g. `NYC · DAY ONE`. No broadcaster watermark, no logo.
- Text is real HTML text over the scene (kinetic headlines), never
  baked into an image.

## Per-disaster accent rotation

The navy ground stays fixed; the accent rotates per disaster
(decided at the Arena verdict, Nov 28): Volcano — hot orange / ash;
Meteor — cold blue-white; Tsunami — deep teal; Hurricane — storm
grey-green; Wildfire — ember red. (Moot for the all-earthquake
10-day run, but keep it for any future disaster.)

## Motion rules (measured targets — build to these numbers)

- **Motion 6.0–14.5% pixel change over any 0.5 s window**
  (measured on the Day 1 test). Never static, never frantic.
- **Camera drifts >50% of the time** — smooth continuous
  scale+pan drift (sine-based) on every shot. Apply a `cam` drift
  target to the main scene group of each shot.
- **Something changes in ~4/5 frames.** Smooth sine calm motion,
  not stepped motion. The winner had **0 frozen seconds**.
- **New element ~every 3 s.** A stepped reveal (`data-at`
  timestamps) lands a new card, label, or figure about every
  3 seconds.
- **Hard cut ~every 7 s.** Shot changes are hard cuts on the
  narration beat, not dissolves.
- **Opening slot pop-in must fire** on frame one.
- Target feeling (Syed, Nov 28): *"not a lot going on, but
  everything is moving; the colors are absolutely beautiful; the
  animation makes users feel comfortable."*

## Build pipeline (exact)

One self-contained HTML file per episode, code-drawn SVG + CSS + JS.
No image files, no AI stills, no video clips.

```
day-XX-<slug>/
  index-<style>-vertical.html   # single self-contained file, 1080x1920
  narration.wav                 # supplied separately; NOT part of the skill
  → vox-render.mjs → day-XX-<slug>-vertical.mp4
```

1. Write the HTML: `html,body` 1080x1920, `overflow:hidden`;
   `#stage` 1080x1920; nine `.shot` divs, `position:absolute;
   inset:0`, only one `.on` at a time; each shot carries
   `data-start` / `data-end`, stepped elements carry `data-at`.
2. Draw every scene as inline SVG inside its shot: skyline, map,
   street, room, table, chart, wires, stairs. Flat fills from the
   palette above. Glow overlay div + grain overlay + vignette per
   shot.
3. Kinetic headlines as real text over the SVG. Huge bold sans.
   Headline reveals stepped on `data-at` timestamps synced to the
   narration.
4. Camera drift: wrap each shot's main scene group in a `.cam`
   element; the seek function applies a slow sine scale+pan over
   the shot's duration.
5. Seekable page: `window.seek(t)`; all animation a pure function
   of `t`.
6. Render with the shared renderer (see Shared base spec), then mux
   the narration in. 778 frames at 24 fps.
7. Render queue: 2 slots, cooperative — never `pkill`, never force
   a slot. A render interrupted by a restart resumes from surviving
   frames.
8. Narration reuse: the same narration audio is reused across style
   tests of the same day. No audio files are included in this skill.

## Worked Day 1 example — NYC Earthquake

9 shots, 1080x1920, 32.4 s, 24 fps (778 frames).

| Shot | Time | Visual | Headline / fact |
|---|---|---|---|
| S1 | 0.0–4.8 s | Navy skyline, glowing amber sun, cream buildings, falling bricks | "HOW DO YOU SURVIVE **DAY ONE**?" |
| S2 | 4.8–8.3 s | Map card, East Coast, red star at NYC | APRIL 5, 2024 · magnitude 4.8 · **180,000+** felt it, VIRGINIA TO MAINE |
| S3 | 8.3–11.3 s | Street, people hurrying away from buildings | 2011 — MILLIONS HURRIED OUTSIDE |
| S4 | 11.3–14.3 s | Real person on hands and knees (Figure Rules) | **DROP** |
| S5 | 14.3–17.7 s | Whole sturdy table, person underneath covering head and neck | **COVER** — COVER YOUR HEAD AND NECK UNDERNEATH A STURDY TABLE |
| S6 | 17.7–20.5 s | Two fingered hands gripping a table leg | **HOLD ON** |
| S7 | 20.5–23.9 s | Seismograph chart, red spike + smaller aftershock spikes | EXPECT **AFTERSHOCKS** |
| S8 | 23.9–30.4 s | Leaning pole, sagging wire, stairs | Stay **30 FEET** from wires · STAIRS ONLY AFTER SHAKING STOPS |
| S9 | 30.4–32.4 s | Calm skyline at sunrise | Takeaway: **DROP · COVER · HOLD ON** |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| DROP reads as a table | Capsule/silhouette figure | Redraw per the Figure Rules — three-quarter view, arched back, distinct bent limbs; check at thumbnail size |
| COVER person is a dark blob | Featureless figure under table | Give the person distinct head, hair, posture, limbs — never a single blob |
| HOLD ON shows a giant letter/shape | Abstract placeholder art | Real fingered hands + real table leg only |
| Dead navy band mid-frame | Scene drawn short of full height | Fill the whole 1080x1920 frame, every shot |
| Opening headline never appears | Pop-in step not wired to `seek(0)` | Wire the first reveal to t=0; verify in the MP4 |
| Flatness >90% | Missing glows/gradients/grain | Add sun/lamp glow, soft shadows, grain at .05 |
| Motion <6% per 0.5 s | Camera drift missing on a shot | Add `.cam` drift target to that shot's scene group |
| Render killed mid-way | Restart / queue contention | Re-run; it resumes from surviving frames |
| Text-only frame | Shot with headline but no scene | Draw a real scene behind every headline |

## What it will not do

No photorealism, no AI-generated frames, no LTX / Qwen / Flow
video. No Kurzgesagt identity: no bird mascot, no logo, no exact
compositions. No serif italics, no halftone, no torn paper, no
fringe edges. No text-only shots, no frozen shots, no placeholder
audio. No new disaster accent outside the rotation above without a
decision. It does not write the narration or source the facts —
those come from the episode brief (Ready.gov / CDC).

---

# Style 2 — Flat Vector Code (Arena runner-up, maximum motion)

The Kurzgesagt method, rebuilt in code: flat vector motion
graphics where the agent writes the drawing and the animation.
Nothing is generated as an image or a video frame — every shape is
SVG drawn and moved by code, frame by frame. The result feels
alive because it never stops moving.

**Provenance:** Arena rank 2 — lost the final 59–54 to Flat Vector
Explainer. Day 1 test (NYC Earthquake) DONE Nov 28, verified by
eye, all 9 shots, 1080x1920, 32.4 s. Reference: DAM, "I Had Fable
5.2 Make the Same Kurzgesagt Style Video at Every Effort Level"
(video ID `AGNyrNUe4sc`). Copy the **method and the motion
rules**. Do NOT copy Kurzgesagt's palette, bird characters, logos,
footage or trade dress.

## Palette (measured from the Day 1 build file)

| Role | Hex | Notes |
|---|---|---|
| Darkest flat navy | `#14213D` | Dominant dark; 0 near-black pixels — never pure black |
| Cream | `#FBF7EE` | Headline text, light fields |
| Pale cream | `#F1E6D0` | Secondary light field |
| Red | `#B8312A` | Pills, rings, epicenter star, numbers |
| Yellow | `#F2C230` | Sun, highlights, chips |
| Teal | `#178A7A` | Flat teal accent (ocean) |
| Pale teal | `#DCEFE9` | Map / ocean background |
| Dark gold | `#A68B2E` | Small accents only |

The brief describes the Kurzgesagt look as "saturated orange /
yellow / teal / pink on deep navy / purple" — the Day 1 build as
shipped contains no orange, pink or purple hex codes. Do not invent
them; if a new day needs them, pick them deliberately and record
them, do not claim they came from the Day 1 build.

## Line work and flatness

- Flat fills, thick navy outlines on cards, chips and pills
  (4–5 px `#14213D` borders).
- No torn paper, no shadows, no grain, no halftone, no vignette,
  no fringe. No serif italics — the same bold sans everywhere.
- Flat dot grid backgrounds instead of line grids (softer vector
  feel). Almost no pure black anywhere.

## Characters

Simple flat vector figures — no Kurzgesagt bird characters, no
copied mascots. The Day 1 capped figure (face, red cap, hands,
feet) is reused from the shared Day 1 figure model so DROP / COVER
/ HOLD ON read clearly — under the Figure Rules above, not the old
checklist.

## Text

- White / cream bold sans headlines with a navy outline (`.ol`
  treatment: cream `#FBF7EE` text with a `#14213D` stroke and
  offset shadow copies).
- Red pills with cream text and a navy outline for numbered steps
  ("1. DROP", "2. COVER", "3. HOLD ON" — keep on one line,
  `white-space: nowrap`; the Day 1 build dropped the HOLD ON pill
  to 110 px so it fits).
- Numbers in red on yellow with a navy outline (e.g. "180,000+").
- Text only as short headlines, pills and labels. No paragraphs.

## Motion rules — the heart of this style

- **Constant motion.** Measured on the Day 1 test: 9.7–58.9%
  pixel change in every sampled 0.5 s window. Never static.
  Camera drifts on every shot; something is animating ~75% of
  the time.
- **Camera on every shot:** continuous slow pan/zoom — scale
  drifting 1.00 → ~1.05 across the shot, small horizontal pan
  (direction alternates per shot), small vertical drift.
- **Smooth, never stepped:** all motion is sine-based
  (`Math.sin`), never stepped frame-to-frame. Stepped motion reads
  as a bug.
- **Per-shot ambient animation** (give every shot at least one):
  sun swaying slowly, rings fading/pulsing, epicenter star
  pulsing; dust fading/pulsing, DROP ring breathing; lamp swaying,
  HOLD ON hands pulsing gently; ground-wave and wire drifting
  sideways, birds drifting.
- **Easing:** ease-in-out on every move, gentle squash and
  stretch, staggered timing between elements.
- **Narration pace:** ~2.5 words/sec (briefing figure — treat as
  a pacing target, not a verified measurement).
- **Loop:** each scene element loops seamlessly over 4–6 s with
  no visible jump.
- Contrast: Flat Vector Story is deliberately quiet; Flat Vector
  Explainer sits between the two. Code is the busy one — if a shot
  ever sits still, it is wrong.

## Build pipeline

Code-drawn only. An agent writes code that draws and animates SVG
vector shapes frame by frame. NOT an AI video generator, NOT an AI
image generator.

1. **Start from the proven geometry, restyle in code.** The Day 1
   build was produced by a transform script (`build.py`) that took
   the proven vertical geometry and restyled it: torn clip-paths
   removed, card/chip shadows replaced with thick navy outlines,
   grain / halftone / vignette / fringe removed, serif italics
   replaced with the same bold sans, headline outline (`.ol`) and
   teal accent (`.teal`) classes added, animation-target IDs added
   (`s1sun`, `s2rings`, `s2star`, `s3dust`, `s4ring`, `s5lamp`,
   `s6hand1`, `s6hand2`, `s7wave`, `s8wire`, `s9birds`). Follow that
   pattern for a new day: keep proven geometry, restyle by
   transform, add IDs for every continuous-animation target.
2. One single self-contained HTML file, 9 shots, vertical
   1080x1920, ~32.4 s. Shot timings Day 1: S1 0–4.8, S2 4.8–8.3,
   S3 8.3–11.3, S4 11.3–14.3, S5 14.3–17.7, S6 17.7–20.5,
   S7 20.5–23.9, S8 23.9–30.4, S9 30.4–32.4. Each shot a `.shot`
   element with `data-start` / `data-end`. The seek function
   applies the camera pan/zoom to the active shot and calls the
   pulse / sway / drift helpers every frame.
3. Narration: reuse the existing mix for the day. Do NOT re-record.
4. Render with `vox-render.mjs` (see Shared base spec), mux with
   ffmpeg.
5. **Measure the motion** — a Code build that is not measurably
   moving in every 0.5 s window has failed its own style rule.

## Worked Day 1 example — NYC Earthquake, 9 shots, 32.4 s

| # | Shot | Time | What happens (Code) | Headline / on-screen text |
|---|---|---|---|---|
| 1 | Question | 0–4.8 s | Skyline, slowly swaying sun, camera drifting; headline pops in with navy outline | A HUGE EARTHQUAKE JUST HIT NEW YORK |
| 2 | 2024 proof | 4.8–8.3 s | Flat teal map, epicenter star pulsing, rings fading/pulsing | APRIL 5, 2024 / MAGNITUDE 4.8 / 180,000+ (red on yellow, navy outline) / FELT FROM VIRGINIA TO MAINE |
| 3 | 2011 turn | 8.3–11.3 s | Street, dust fading/pulsing, figures hurrying outside | MILLIONS HURRIED OUTSIDE — THAT WAS THE DANGER (2011 quake, magnitude 5.8, Virginia) |
| 4 | DROP | 11.3–14.3 s | Capped person on hands and knees; red ring breathing around the figure | 1. DROP |
| 5 | COVER | 14.3–17.7 s | Whole table, lamp swaying gently, person readable underneath; table is the hero | 2. COVER |
| 6 | HOLD ON | 17.7–20.5 s | Two hands pulsing gently on one real table leg, whole leg visible | 3. HOLD ON |
| 7 | Aftershocks | 20.5–23.9 s | Seismograph trace draws itself; ground wave drifting sideways | EXPECT AFTERSHOCKS |
| 8 | Wires + stairs | 23.9–30.4 s | Wire swaying, spark; figure well back; then stairs with EXIT sign, figure walking down | STAY 30 FEET BACK / USE THE STAIRS |
| 9 | Takeaway | 30.4–32.4 s | Calmed scene; birds drifting; three-part card builds with outlined words | DROP. COVER. HOLD ON. / NYC · DAY ONE |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| A 0.5 s window shows ~0% pixel change | Camera drift or ambient animation missing on that shot | Add a camera drift + at least one pulse/sway/drift target to that shot |
| Motion looks stepped / jerky | A stepped helper survived | Replace with smooth sine versions |
| Near-black pixels present | Pure black or dark shadow crept in | Recolour to flat navy `#14213D`; remove shadows |
| Pill text wraps / overlaps the tabletop | Pill font too large for its width | Drop the font size until it fits one line; `white-space: nowrap` on all pills |
| Headline fully visible at t=0 | Pop-in not wired to the seek clock | Tie the pop-in to `window.seek(t)` time, not to page load |
| Figure does not read as a person in DROP | Cap, face, hands or feet missing or merged | Rebuild from the capped-figure model under the Figure Rules |

## What it will not do

It will not use an AI video or image generator at any point. It
will not copy Kurzgesagt's palette, bird characters, logos,
footage or trade dress. It will not sit still — a calm, quiet video
is a Flat Vector Story brief, not a Code brief. It will not use AI
stills, AI video frames, or photorealistic imagery. Do not mix the
other Flat Vector styles' palettes, motion rules or references into
this one.

---

# Style 3 — Watercolor Story (painted stills — LABEL FLAG)

The Vox Disaster Series in watercolor: loose painted washes on
textured cold-press paper, soft bleeding edges, gentle
granulation — a storybook painting that moves. The stills are
painted scenes; the motion is code-built pans, zooms, and kinetic
headlines over them.

**Provenance:** Arena rank 3 of 8. Day 1 test (NYC Earthquake)
DONE Nov 28, verified by eye, all 9 shots, 1080x1920, 32.4 s.

## ⚠️ Label caveat — READ BEFORE PUBLISHING (unresolved, flag — do not disqualify)

- **This style's stills are AI-generated.** The series standing
  rule is "publishable WITHOUT an AI label — illustrated /
  code-built only." **As tested, Watercolor Story does NOT meet
  that rule:** the pictures are generated stills, and only the
  motion, framing, and headlines are code-built.
- **The label risk is unresolved.** Do not publish a Watercolor
  Story episode without a decision on the AI label, and do not
  claim the episode is label-free.
- The honest split: the *animation* (pans, zooms, kinetic text,
  framing) is code-built and label-safe; the *stills* are
  generated images. If the label question is ever resolved in
  this style's favour, it will be because of the stills, not the
  animation.

## What it looks like

### The stills

- **Watercolor illustration**, not a photograph: loose watercolor
  washes on textured cold-press paper, visible paper grain, soft
  bleeding edges, gentle granulation, muted palette with warm red,
  mustard yellow, and deep navy accents, warm natural colors,
  true colors, no color cast, hand-painted, clearly illustrated.
- **Negative (what the stills must never be):** photorealistic,
  photographic, cinematic, 3D render, digital photo, text,
  letters, words, watermark, logo, blurry, deformed, distorted
  hands, extra fingers, grotesque, low quality.
- **No text inside the stills.** All words are real HTML text laid
  over the still at animation time — never baked into the painting.
- One still per shot (9 stills for Day 1), portrait 1440x2560
  source, framed into the 1080x1920 vertical frame in code.

### Palette (HTML frame hex codes, measured from the Day 1 build)

| Role | Hex | Notes |
|---|---|---|
| Paper | `#FBF7EE` | Page / card ground |
| Deep navy | `#14213D` | Dark ground, text on light |
| Amber yellow | `#F2C230` | Sun, highlights |
| Signal red | `#B8312A` | Accents, danger |
| Warm cream | `#F1E6D0` | Cream backgrounds |
| Muted gold | `#A68B2E` | Minor fill tone |

The stills themselves carry the watercolor palette (warm red,
mustard yellow, deep navy on warm cream paper); the HTML frame
uses the six hex codes above so headlines, pills, and cards match
the paintings.

### Line work and texture

- Soft bleeding edges, granulation, visible cold-press paper
  grain — the opposite of hard vector edges. Nothing is
  razor-sharp except the headline text.
- Paper grain overlay in the HTML frame: SVG turbulence noise,
  `opacity:.08`, `mix-blend-mode:multiply`. Soft vignette.
- Headlines huge, bold, condensed sans (Arial Narrow /
  HelveticaNeue-CondensedBold / Franklin Gothic Medium, weight
  900), white on navy or navy on cream, amber for the key phrase
  — same kinetic-headline system as the other Vox styles, real
  text over the scene.

### Characters

Painted people inside the stills: a person on hands and knees
(DROP), a person crouched under a table (COVER), two hands
gripping a table leg (HOLD ON), people hurrying down a street.
**DROP reads clearly as a person** in this style — the figure's
head is bowed down, but the pose still reads. That is the one
style in the test (with Flat Vector Story) whose DROP read as a
person without fixes. **COVER is the known break in this style**
— the tabletop is out of frame in the Day 1 test. Do not ship
S5 as-is; regenerate the still with the table fully in frame, or
reframe — do not ship S5 as tested.

## Motion rules

The stills do not move on their own. All motion is code, applied
in the HTML at render time:

- **Pans and zooms:** each still sits inside a `.wc` frame with
  `object-fit:cover`; the seek function applies a slow
  `translate + scale` drift over the shot (Ken Burns-style).
  Gentle and continuous — never a fast whip or a hard zoom.
- **Per-shot framing:** `object-position` picks the band of the
  still that stays in frame. Day 1 values (re-measure per still,
  do not copy blindly): S1 skyline `50% 35%` (keep the spire in
  frame); S4 DROP figure `50% 62%`; S5 COVER `50% 72%`; S6 HOLD
  ON hands `50% 55%`; S7 chart `50% 75%`.
- **Kinetic text:** headlines and data cards step in on `data-at`
  timestamps synced to the narration.
- **Camera drift on every shot** — the frame is never frozen.
- **Hard cuts** between shots on the narration beat.
- Target feeling (Syed, Nov 28): *"not a lot going on, but
  everything is moving; the colors are absolutely beautiful; the
  animation makes users feel comfortable."*

## Build pipeline (exact)

One self-contained HTML file per episode: the stills are embedded
in the HTML (base64) so the file renders anywhere, then rendered
to MP4.

```
day-XX-<slug>/
  stills/                          # 9 painted stills, portrait source
  index-watercolor-final.html      # single self-contained file, 1080x1920
  narration.wav                    # supplied separately; NOT part of the skill
  → vox-render.mjs → day-XX-<slug>-vertical.mp4
```

1. **Generate the 9 stills, one at a time, sequentially, with Moss
   Image** (settings below — ComfyUI, model
   `moss_image_sft_int8_convrot`). One still per shot (prompts
   below). No LoRA, no prompt enhancement, no photoreal words.
   Portrait source 1440x2560. **Qwen Image 2.1 is retired — do not
   use it anywhere in this pipeline** (Nov 30, 2026: its outputs
   were multicolour noise and blank grey paper).
2. **Verify each still decodes cleanly** in PIL / ffmpeg / Chrome
   before embedding — a still that decodes as noise is unusable for
   video. Regenerate it with Moss Image; do not try to repair it.
3. **Embed the stills** into the HTML as base64 (`embed_stills.py`
   pattern) so the page is a single self-contained file.
4. **Frame each still in code:** `.wc img { object-fit:cover }`
   plus a per-shot `object-position`. Check every shot's framing
   from a rendered frame — a wrong `object-position` crops the
   subject out entirely.
5. Kinetic headlines as real text over the stills, stepped on
   `data-at` timestamps synced to the narration.
6. Seekable page: `window.seek(t)`; all animation a pure function
   of `t`.
7. Render with the shared renderer (see Shared base spec), then
   mux the narration in.
8. Render queue: 2 slots, cooperative — never `pkill`, never force
   a slot. Narration reuse: same audio across style tests of the
   same day.

### Day 1 still prompts (the exact briefs used)

Style suffix appended to every prompt: *"watercolor illustration,
loose watercolor washes on textured cold-press paper, visible paper
grain, soft bleeding edges, gentle granulation, muted palette with
warm red, mustard yellow and deep navy accents, warm natural colors,
true colors, no color cast, hand-painted, clearly illustrated not a
photograph, no text, no letters."*

| Still | Prompt |
|---|---|
| S1 skyline | New York City skyline during an earthquake, tall buildings leaning and tilted at slight angles, cracks running through the street, a few bricks falling from a building, bright sun in a pale sky, wide view, dramatic but painterly |
| S2 map | Vintage hand-painted watercolor map of the United States East Coast, Atlantic coastline curving down the right side, soft blue ocean wash, land in warm cream, a small red star marking near New York City, faint dashed circles radiating from the star, compass rose in the corner, antique cartography style |
| S3 street | City street scene, five people hurrying away from tall buildings toward the viewer, coats and hats, small bricks falling from a cracked building facade, puffs of dust at the sidewalk, urgent movement, midday light |
| S4 DROP | A person on hands and knees on a wooden floor, side view, full body visible, kneeling low with hands flat on the floor, plain interior wall behind, calm instructional pose |
| S5 COVER | Cozy living room interior, a sturdy wooden dining table fully visible in the center of the frame, all four legs and the whole tabletop in view, a person crouched underneath the table covering their head with their arms, window with daylight, bookshelf and floor lamp, a book falling from the shelf |
| S6 HOLD ON | Extreme close-up of two hands gripping a thick wooden table leg tightly, fingers wrapped around the wood, only the hands and the table leg fill the frame, warm wood tones, nothing else visible |
| S7 seismo | Seismograph chart on white paper, a bold jagged red line spiking high then smaller navy aftershock spikes trailing across a faint grid, scientific chart, slight paper curl at the edges, top-down flat view |
| S8 wires | City street corner with a leaning wooden utility pole and a sagging power line drooping low toward the ground, small yellow spark where the wire nears the pavement, red dashed arc painted on the sidewalk marking a safe distance, a concrete stairwell with a glowing EXIT sign above a door in the background |
| S9 calm | Calm New York City skyline at sunrise, buildings standing straight and still, soft golden sun, a few small birds in a pale blue sky, peaceful morning light, wide view |

Generation settings (Moss Image on ComfyUI — proven in the Nov 30
S1 comparison: 2nd place behind Gemini, best local option):
model `moss_image_sft_int8_convrot`, euler / simple, cfg 3, 50
steps, 9:16 portrait (1.5 MP), one still at a time, sequential.
Negative: nsfw, worst quality, bad anatomy, watermark, jpeg
artifact, wax looks, plastic look, text, logo, poster typography,
distorted hands, extra people, modern objects. Append the
watercolor style suffix to every prompt.

## Worked Day 1 example — NYC Earthquake

| Shot | Time | Still | Headline / fact |
|---|---|---|---|
| S1 | 0.0–4.8 s | Skyline quaking, bricks falling | "HOW DO YOU SURVIVE DAY ONE?" |
| S2 | 4.8–8.3 s | Vintage East Coast map, red star at NYC | APRIL 5, 2024 · magnitude 4.8 · **180,000+** felt it, VIRGINIA TO MAINE |
| S3 | 8.3–11.3 s | Street, five people hurrying away | 2011 — MILLIONS HURRIED OUTSIDE |
| S4 | 11.3–14.3 s | Person on hands and knees (head bowed, still reads clearly) | **DROP** |
| S5 | 14.3–17.7 s | Living room, table + person underneath — **CAVEAT: tabletop out of frame** | **COVER** |
| S6 | 17.7–20.5 s | Two hands gripping a table leg | **HOLD ON** |
| S7 | 20.5–23.9 s | Seismograph chart, red spike + aftershocks | EXPECT **AFTERSHOCKS** |
| S8 | 23.9–30.4 s | Leaning pole, sagging wire, stairs + EXIT sign | Stay **30 FEET** from wires · STAIRS ONLY AFTER SHAKING STOPS |
| S9 | 30.4–32.4 s | Calm skyline at sunrise | Takeaway: **DROP · COVER · HOLD ON** |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Still decodes as NOISE in PIL / ffmpeg / Chrome | Corrupt PNG output from the generator | **Regenerate the still with Moss Image, same prompt** — do not try to repair it. If Moss output repeatedly fails to decode, fall back to ZImage Turbo for that still only. |
| Subject cropped out of frame | Wrong `object-position` for that still | Re-measure per still from a rendered frame |
| S5 COVER breaks the rule | Tabletop out of frame | Regenerate the still with the table fully in frame, or reframe — do not ship S5 as tested |
| S4 head bowed down | Generated pose | Acceptable as tested; re-roll only if the pose stops reading as a person |
| Frozen frame | No pan/zoom applied to a still | Every still gets a translate+scale drift over its shot |
| Text baked into a still | Generator added letters | Re-roll the still; never ship a still with baked-in text |
| Label claimed as "no AI label" | Stills are generated | Do not claim it. Flag the label question and wait for a decision. |

## What it will not do

No photorealism, no photographic / cinematic / 3D-render stills.
No text baked into stills, no watermarks, no logos. No Qwen Image
2.1 anywhere in this pipeline — retired Nov 30, 2026. No text-only
shots, no frozen shots, no placeholder audio. It does not resolve
the AI-label question — that decision sits with the user, flagged,
not assumed. It does not write the narration or source the facts.

---

# Style 4 — Flat Vector Story (quiet, diagram-led)

A diagram-led flat explainer style: muted colours, bold headlines,
props that explain the facts. Calm, clear, and deliberately simple
— the picture explains, the headline lands, the camera barely
moves. The quiet one of the three Flat Vector styles.

**Provenance:** Arena rank 4. Day 1 test (NYC Earthquake) DONE
Nov 28, verified by eye, all 9 shots, 1080x1920, 32.4 s. Reference:
Grow With Kaz, "I Created a NEW 2D Animation Style Using Claude
AI" — video ID `bxfmJLSHLCg`. **Syed watched the Day 1 test and
said: "I still don't like it much."** Do not pitch this style as
the series pick; use it only when he asks for it by name or for a
diagram-led one-off. **Nov 30 update:** Day 2 Aftershocks is
building in this style at Syed's request — keep the research on
this style going. Do not confuse it with Flat Vector Explainer
(the winner) or Flat Vector Code — the three Flat Vector names are
distinct.

## Palette — muted base, loud pops (measured from the Day 1 build)

| Role | Hex | Notes |
|---|---|---|
| Ink / outline | `#2B2B2B` | Dominant dark; thin–medium outlines |
| Cream background | `#F5EFE0` | Main light field |
| Beige | `#E8DCC8` | Secondary light field |
| Pale cream | `#EFE6D2` | Tertiary light field |
| Navy | `#22395A` | Deep navy field |
| Slate blue | `#5B7A99` | Muted blue field |
| Light blue | `#8FB3D9` | Small accents only |
| Grey-brown | `#8A7D6B` | Muted brown-grey field |
| Brown | `#4A3226` | Dark brown detail |
| Warm amber | `#E8A94C` | Warm pop |
| Yellow | `#F2C230` | Measurement devices, sun, highlights |
| Peach | `#F2C9A0` | Skin / light warm fill |
| Red | `#C0392B` | Headline underlines, pills, danger |
| Salmon-pink | `#D96A4E` | Headline / pop accent |
| Light salmon | `#F2A08A` | Small salmon accents |

Muted overall (navy / slate blue / beige / grey-brown / warm amber)
with red, yellow and salmon-pink pops. No pure black, no gradients,
no grain, no paper texture.

## Line work and flatness

- Truly flat: solid fills, thin–medium outlines, no gradients, no
  grain, no halftone, no vignette, no drop shadows.
- Shapes are simple geometric vector forms — rounded rectangles,
  circles, straight arrows, clean pictograms.
- If a shape looks shaded, textured or 3D, it is wrong for this
  style.

## Characters

- One capped figure reused everywhere: face, red cap, hands, feet.
  Simple flat forms — dot eyes, line mouth, flat torso and limbs.
  **This capped figure is the model that fixed DROP in the Flat
  Vector Explainer rebuild**, so keep its construction consistent:
  the same person in every shot, recognisable by the red cap.
- Figures are diagram characters, not portraits. Keep them small
  enough that the diagram prop or headline stays the hero; the
  person illustrates the action, the prop carries the fact.
- DROP / COVER / HOLD ON per the Figure Rules above (face, red
  cap, hand and both feet on the floor, all clearly visible).

## Text

- Heavy bold sans headlines (Arial Narrow / Franklin Gothic Medium
  family; headline sizes 110–150 px at 1080 wide).
- Small white captions for supporting lines (26–44 px).
- Headlines are short and kinetic: they pop in at the shot start,
  word by word or letter by letter. The opening pop-in must fire —
  at t=0 only the first letter(s) are visible, never the full
  settled headline.
- Text only as short headlines and captions. No paragraphs, no
  body copy on screen.

## Diagram props — the signature of this style

Props do the explaining. Day 1 used three, and any new day in this
style needs the same kind of prop per fact shot:

- "APRIL 5" calendar (date proof).
- "180,000+" data card (scale proof).
- "30 FEET" measurement arrow (distance rule).

A fact without a prop is a missed beat in this style: if the
narration states a number, a date or a distance, draw it as a
labelled prop, not as plain text alone.

## Motion rules

- Limited, simple movement. The calmest of the three Flat Vector
  styles: scenes cut every ~3–6 s (Day 1 shots run 3.0–6.5 s each),
  and inside a shot the motion is small.
- Camera: slow pans and zooms only — a gentle scale drift (about
  1.00 → 1.05 across a shot) and a small pan. No fast zooms, no
  whip pans, no shake, no stepped/jerky motion. Motion must be
  smooth (sine-based), never stepped frame-to-frame.
- Primary motion per shot: one clear action (a figure dropping, a
  ring pulsing, a trace drawing itself, a prop popping in).
- Secondary motion: small idle drift, a sun or ring breathing, a
  lamp swaying. Keep it subtle — the viewer should feel calm, not
  busy.
- Loop: each scene element loops seamlessly over 4–6 s with no
  visible jump.
- Freezes: never leave a shot fully static. Something small must
  always be moving, but nothing should shout.
- Contrast: Flat Vector Code demands constant motion; Flat Vector
  Explainer sits between the two. Story is the quiet one — if it
  feels busy, it is wrong.

## Build pipeline

Code-drawn only. No AI stills, no AI video frames, no generated
images anywhere.

1. Write one single self-contained HTML file — inline CSS + JS, no
   external libraries, no external images. Draw everything with
   SVG or canvas. Smooth 60 fps with `requestAnimationFrame`. Set
   `window.__vox = { duration: 32.4 }` and implement a seekable
   `window.seek(t)`.
2. Structure: 9 shots, vertical 1080x1920, ~32.4 s. Shot timings
   Day 1: S1 0–4.8, S2 4.8–8.3, S3 8.3–11.3, S4 11.3–14.3,
   S5 14.3–17.7, S6 17.7–20.5, S7 20.5–23.9, S8 23.9–30.4,
   S9 30.4–32.4. Each shot a `.shot` element with `data-start` /
   `data-end`.
3. Narration: reuse the existing mix for the day. Do NOT re-record.
4. Render with `vox-render.mjs` (see Shared base spec), mux with
   ffmpeg. 778 frames at 24 fps. 2-slot cooperative queue — never
   kill render processes, never bypass the queue; if interrupted,
   resume from surviving frames.
5. Verify (see Verification checklist below) before calling
   anything done.

## Worked Day 1 example — NYC Earthquake, 9 shots, 32.4 s

| # | Shot | Time | What happens (Story) | Headline / on-screen text |
|---|---|---|---|---|
| 1 | Question | 0–4.8 s | Skyline, sun, capped figure; headline pops in letter by letter | A HUGE EARTHQUAKE JUST HIT NEW YORK |
| 2 | 2024 proof | 4.8–8.3 s | Map with epicenter star and rings; "APRIL 5" calendar prop and "180,000+" data card | APRIL 5, 2024 / MAGNITUDE 4.8 / 180,000+ FELT IT / VIRGINIA TO MAINE |
| 3 | 2011 turn | 8.3–11.3 s | Street scene, small figures hurrying outside in a line | MILLIONS HURRIED OUTSIDE — THAT WAS THE DANGER (2011 quake, magnitude 5.8, Virginia) |
| 4 | DROP | 11.3–14.3 s | Capped person drops to hands and knees — face, red cap, hand and both feet on the floor | 1. DROP |
| 5 | COVER | 14.3–17.7 s | Whole table in frame, lamp on top, person readable underneath; table is the hero | 2. COVER |
| 6 | HOLD ON | 17.7–20.5 s | Hands only: two hands gripping one real table leg, whole leg visible | 3. HOLD ON |
| 7 | Aftershocks | 20.5–23.9 s | Seismograph trace draws itself; ground waves ripple | EXPECT AFTERSHOCKS |
| 8 | Wires + stairs | 23.9–30.4 s | Pole with sagging wire and spark, figure standing well back ("30 FEET" measurement arrow prop); then stairs with EXIT sign, figure walking down | STAY 30 FEET BACK / USE THE STAIRS |
| 9 | Takeaway | 30.4–32.4 s | Calmed scene; three-part card builds | DROP. COVER. HOLD ON. / NYC · DAY ONE |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Style reads as Flat Vector Explainer or Code | Pops too loud, motion too busy, or glow/texture crept in | Strip gradients, grain and glow; slow the camera; cut secondary motion back |
| A shot feels frozen | No secondary motion on that shot | Add one small drift/breathe (sun, ring, lamp sway) — never a big move |
| Headline fully visible at t=0 | Pop-in not wired to the seek clock | Tie the pop-in to `window.seek(t)` time, not to page load |
| Figure does not read as a person in DROP | Cap, face, hands or feet missing or merged into the floor | Rebuild from the capped-figure model under the Figure Rules |
| A number is spoken but not drawn | No diagram prop for that fact | Add a calendar / data card / measurement arrow for it |
| Render interrupted | Environment, not the page | Resume from surviving frames via vox-render.mjs; never pkill renders |

## What it will not do

It will not win a loudness contest: no busy motion, no glow, no
texture, no 3D shading. If the brief needs energy, use Flat Vector
Code instead. It will not carry a day without diagram props — a
fact-heavy script with no drawn numbers/dates/distances is a bad
fit. It will not use AI stills, AI video frames, or photorealistic
imagery. Do not mix the other Flat Vector styles' palettes, motion
rules or references into this one.

---

# Style 5 — Vox v3 (richer code-drawn Vox)

A Vox-style documentary explainer built as one self-contained HTML
file, then rendered to MP4. Every frame is code-drawn SVG. No video
generator, no stock footage, no AI stills.

Vox v3 is the richer version of the Vox explainer style: more
drawing in every shot than the earlier v2 — extra buildings, map
labels, street and room detail, trace annotations — and the stepped
"motion on twos" of the original Vox skill is replaced with smooth
sine calm motion.

**Provenance:** Day 1 test (NYC Earthquake) DONE Nov 28, verified
by eye, all 9 shots, 1080x1920, 32.4 s, 778/778 frames rendered.
Arena rank 5 of 8.

## Palette (exact — taken from the Day 1 build)

| Swatch | Hex | Use |
|---|---|---|
| Vox red | `#B8312A` | Headlines, pills, danger, falling bricks |
| Cream | `#F1E6D0` | Buildings, secondary paper |
| Paper | `#FBF7EE` | Backgrounds, cards |
| Navy | `#14213D` | Text, ground, night shots, kinetic-text end colour |
| Yellow | `#F2C230` | Accent, sun, measurement labels, kinetic-text start colour |
| Dark gold | `#A68B2E` | Kinetic-text midpoint (yellow fading to charcoal) |

Never introduce a colour outside this set without a reason written
in the shot list. The frame is warm paper and navy, with red and
yellow as the only loud notes.

## Line work and texture

- Torn paper cards with small drop shadows; torn edges on every
  card.
- Halftone dots, paper grain and fine film grain over the whole
  frame.
- Colour fringing at the frame EDGES ONLY, plus a soft vignette.
- Bold condensed sans-serif type, fully formed as blocks. No
  gradients on text, no glow, no bouncing.
- Real drawn objects in every shot — buildings, maps, streets,
  rooms, charts — never a bare line or bar moving across the
  screen.

## Richer drawing (what makes this v3, not v2)

- **Skyline:** extra buildings with windows, leaning tower,
  falling bricks, cracked ground band.
- **Map:** labelled east-coast map — TEWKSBURY, NJ; BOSTON; NEW
  YORK CITY; WASHINGTON, D.C.; MAINE; VIRGINIA; PENNSYLVANIA; NEW
  JERSEY; MARYLAND; CONNECTICUT; DELAWARE; PHILADELPHIA; RICHMOND;
  PROVIDENCE; ATLANTIC OCEAN — with felt rings around the
  epicenter star, city dots and a compass.
- **Street:** shopfronts (CAFE, 5TH AVE), cracked facade, five
  hurrying figures, road with lane markings.
- **Room:** window, picture, shelf with books, lamp, falling book.
- **Chart:** aftershock trace with annotations — time + ground
  motion labels, M 4.8 / M 3.1 / M 2.6 markers, main-shock and
  aftershock traces revealed in sequence.
- **Labels everywhere a fact needs one:** date chips ("APRIL 5,
  2024", "AUGUST 23, 2011"), data cards ("180,000+", "30 FEET"),
  red pill labels (red `#B8312A` background, paper `#FBF7EE`
  text, fully rounded).

## Characters

Simple flat figures with round heads, dot eyes, plain clothing in
the palette above. They must read as people at a glance: head,
torso, arms with hands, legs with feet. DROP / COVER / HOLD ON per
the Figure Rules above.

## Text and kinetic type

- Headlines are short — a few words per line, never a paragraph on
  screen. Text is headlines only; the narration carries the detail.
- **Kinetic headlines:** yellow fill fading to charcoal — each
  headline letter cycles through `data-fills="#F2C230,#A68B2E,
  #14213D"`.
- **Odometer letter cycling:** letters roll through the alphabet
  to their final character.
- **Slot-machine pop-ins:** headline lines with class `slot` pop
  in letter by letter (0.045 s per letter); the opening question
  and the end-card takeaway use this. The opening pop-in MUST fire
  — verify it in the final MP4, do not assume it from the HTML.
- **Red pill labels:** short labels in red pills (see Palette).
- **No typewriter effect.** No gradients on text, no glow.

## Motion rules

- **Smooth sine calm motion — NOT stepped.** Every moving element
  uses a sine envelope that is 0 at both ends of its window, so
  nothing jumps. Sway: `amp * sin(u * PI) * sin(2 * PI * (t - a)
  / 1.6)`; falls (bricks, books): slow smooth fall over 2.4 s
  with smoothstep easing and a gentle sideways drift; people: soft
  bob, `3 * sin(2 * PI * t * 0.7 + phase)`; traces: revealed
  progressively along their path.
- **Measured calm:** 2.40% of pixels change between frames 0.08 s
  apart — continuous, not frozen. The picture is always alive, but
  nothing is busy or loud.
- **Pacing:** 9 shots in ~32.4 s. Each shot holds long enough to
  read aloud. Hard cuts between shots; no transitions.
- **Camera:** no camera moves. The frame is fixed; the drawing
  moves inside it. Full-height frame — no dead band.
- **Loop:** this is a film, not a loop.
- **Freezes:** none allowed. If a shot has no moving element, add
  one — a slow sway, a drifting cloud, a bobbing figure — before
  rendering.

## Build pipeline

1. **Script first.** One line per shot, 9 shots for a ~32 s video.
   Shot 1 is the question itself. Every shot answers something the
   line before it said. The last shot is the takeaway, in five
   words or fewer. Show the script as a numbered list and wait for
   a yes before building.
2. **Facts with sources.** Every name, date and number on screen is
   typed exactly as given in the fact list, each with a source. Add
   nothing not given. Say "looks like", never "is", when the
   research only shows a similarity.
3. **Build one self-contained HTML file.** No external fonts,
   images or libraries. Nothing loaded from the internet. Inline
   SVG scenes, palette strictly as above. Work out every frame from
   the time alone: add `window.seek(seconds)` that draws that exact
   moment.
4. **Render** with `vox-render.mjs` (see Shared base spec). The
   Day 1 v3 render was killed at 672/778 by a restart and finished
   on re-run.
5. **Add narration audio afterwards.** Reuse the existing narration
   mix — do NOT re-record. Mux with ffmpeg; the final file is
   H.264 video + AAC audio.

## Worked Day 1 example — NYC Earthquake

| # | Time | Shot | On screen |
|---|---|---|---|
| 1 | 0.0–4.8 | Question | "A HUGE EARTHQUAKE JUST HIT NEW YORK — BUILDINGS ARE DOWN. HOW DO YOU SURVIVE DAY ONE?" over a shaking skyline |
| 2 | 4.8–8.3 | The quake | Labelled east-coast map; "APRIL 5, 2024 / MAGNITUDE 4.8"; "180,000+ / Did you feel it? / REPORTS / FELT FROM VIRGINIA TO MAINE"; "NEW YORK DOES NOT HAVE AN EARLY WARNING SYSTEM". Source: U.S. Geological Survey |
| 3 | 8.3–11.3 | Last time | Street scene; "AUGUST 23, 2011 / MAGNITUDE 5.8 · VIRGINIA"; "STRONG SHAKING STOPPED AFTER ABOUT 5 SECONDS"; "MILLIONS HURRIED OUTSIDE / WASHINGTON, D.C. · NEW YORK CITY · EASTERN CITIES"; "DANGER FROM FALLING BRICKS AND GLASS". Source: U.S. Geological Survey |
| 4 | 11.3–14.3 | 1. DROP | Real person on hands and knees, red marker circle; "1. DROP / DROP DOWN ONTO YOUR HANDS AND KNEES" |
| 5 | 14.3–17.7 | 2. COVER | Whole sturdy table, person underneath; "2. COVER / COVER YOUR HEAD AND NECK UNDERNEATH A Sturdy Table" |
| 6 | 17.7–20.5 | 3. HOLD ON | Two hands gripping a table leg; "3. HOLD ON / HOLD ON TO YOUR SHELTER UNTIL THE SHAKING STOPS" |
| 7 | 20.5–23.9 | Aftershocks | Trace chart; "EXPECT AFTERSHOCKS / MAIN SHOCK / AFTERSHOCKS / M 4.8 / M 3.1 / M 2.6"; "IF SHAKING STARTS AGAIN — DROP, COVER, HOLD ON". Source: U.S. Geological Survey |
| 8 | 23.9–30.4 | After the shaking | Downed wire + stairs; "30 FEET / DANGER"; "CHECK FOR INJURIES / TREAT ALL WIRES AS live / STAIRS ONLY AFTER SHAKING STOPS — IF TOLD TO LEAVE / EXIT" |
| 9 | 30.4–32.4 | Takeaway | "DROP, COVER, HOLD ON." / "PART ONE" |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Render stops partway (e.g. 672/778) | Machine restart / queue interruption | Re-run the same command — it resumes from surviving frames |
| Picture looks frozen in a shot | No moving element in that shot | Add a sway, drift or bob; re-check pixel change |
| Opening pop-in does not fire | Slot letters not split / timing missed | Check the `slot` split and `data-at`; verify in the MP4, not the HTML |
| Text cut off or overlapping | Card too small for the headline | Shorten the headline or enlarge the card; never shrink type below readable |
| A fact on screen has no source | Fact added during the build | Remove it or add its source to the fact list first |
| Frame has a dead band | Shot content sized for a shorter frame | Rebuild the shot to full 1080x1920 height |

## What it will not do

Invent a fact, a date or a quote. Recreate a real brand's logo
from memory. Claim a trend is caused by one thing — say "one
reason", not "the reason". Use any AI-generated image, video frame
or still. Ship a silent video as finished.

---

# Style 6 — Paper Cutout (layered paper diorama)

A short documentary explainer built as one self-contained HTML
file, then rendered to MP4. Every frame is code-drawn paper shapes.
No video generator, no stock footage, no AI stills.

The look is a handmade paper diorama: kraft cardboard backdrops,
corrugated fluting, paper cutouts stacked in depth, torn edges,
tape strips holding pieces down, and a wood-grain table for the
indoor shots.

**Provenance:** Day 1 test (NYC Earthquake) DONE Nov 28, verified
by eye, all 9 shots, 1080x1920, 32.4 s, 778/778 frames rendered.
Arena rank 6 of 8. Interim Arena (only 2 styles judged): lost to
Paint Doodle 91–96 — the richer still image, but the picture kept
stopping.

## Palette (exact — taken from the Day 1 build)

| Swatch | Hex | Use |
|---|---|---|
| Kraft | `#D9BC8E` | Cardboard backdrops, sky, landmass |
| Kraft dark | `#6E4A2C` | Dark cardboard, deep shadows |
| Kraft mid | `#A67C52` | Mid-tone cardboard layers |
| Wood brown | `#8A5A33` | Wood-grain table, mid browns |
| Light wood | `#C9A06A` | Wood grain highlights |
| Deep wood | `#4A2D14` | Darkest wood, table legs |
| Vox red | `#B8312A` | Headlines, pills, danger, falling pieces |
| Cream | `#F1E6D0` | Paper cutouts, secondary paper |
| Paper | `#FBF7EE` | Foreground paper, cards |
| Navy | `#14213D` | Text, ground, night shots |
| Yellow | `#F2C230` | Accent, sun, measurement labels |
| Dark gold | `#A68B2E` | Kinetic-text midpoint |

The frame is warm kraft and wood first, with the Vox red / navy /
yellow reserved for type and emphasis. Never introduce a colour
outside this set without a reason written in the shot list.

## Line work and texture

- **Corrugated fluting:** vertical fluting lines on the cardboard
  backdrops — the single most important texture cue. Every wide
  backdrop shows it.
- **Torn edges:** every paper card and cutout has a torn,
  irregular edge, never a clean straight cut.
- **Tape strips:** small semi-transparent tape pieces pinning cards
  and labels down, with a slight rotation.
- **Wood grain:** the table and indoor surfaces are wood-grain
  paper — long grain lines over the browns above.
- **Drop shadows:** small soft shadows under each paper layer so
  the depth reads.
- **Bold condensed sans-serif type**, fully formed as blocks. No
  gradients on text, no glow, no bouncing.
- **Halftone and grain are light here** — the paper texture does
  the work; do not bury it under heavy grain.

## Depth — 3 layers per scene

Every scene is built as three paper layers, back to front:

1. **Back layer — backdrop:** kraft sky / wall with fluting, plus
   clouds or distant shapes. Furthest, flattest, lightest.
2. **Mid layer — setting:** buildings, landmass, road, room walls,
   furniture. The scene's geography lives here.
3. **Front layer — subject:** the people, the table, the chart
   card, the headline card. Largest, sharpest, closest to the
   viewer.

Layers move at slightly different rates (see Motion rules) so the
depth is felt, not just drawn. If a scene reads flat, the layers
are not separated enough — increase the shadow and the parallax,
do not add a fourth layer.

## Characters

Simple flat paper figures with round heads, dot eyes, plain
clothing in the palette above. They must read as people at a
glance: head, torso, arms with hands, legs with feet. DROP / COVER
/ HOLD ON per the Figure Rules above. (The Day 1 test build got
COVER wrong — the body under the table was centred instead of the
table. Do not repeat it.)

## Text and kinetic type

- Headlines are short — a few words per line, never a paragraph on
  screen. Text is headlines only; the narration carries the detail.
- **Kinetic headlines:** yellow fill fading to charcoal — each
  headline letter cycles through `#F2C230,#A68B2E,#14213D`.
- **Slot-machine pop-ins:** headline lines pop in letter by letter.
  The opening pop-in MUST fire — verify it in the final MP4, do
  not assume it from the HTML. (It did not fire in the Day 1 test
  build as delivered — verify, do not assume.)
- **Red pill labels:** short labels in red pills (red `#B8312A`
  background, paper `#FBF7EE` text, fully rounded).
- **No typewriter effect.** No gradients on text, no glow.

## Motion rules

- **Gentle continuous motion — everything alive, nothing abrupt.**
  Slow sine drift on skies, suns and clouds; slow sway on
  skylines; people bob gently on a sine; falls (bricks, books)
  are slow smooth drifts down with smoothstep easing over ~1.6 s
  — no stepped jumps.
- **Parallax by layer:** back layer drifts slowest, front layer
  moves most. A few pixels is enough; the depth must be felt, not
  seen.
- **Pacing:** 9 shots in ~32.4 s. Each shot holds long enough to
  read aloud. Hard cuts between shots; no transitions.
- **Camera:** no camera moves. The frame is fixed; the paper moves
  inside it. Full-height frame — no dead band.
- **Loop:** this is a film, not a loop.
- **Freezes — the known weakness of this style.** The Day 1 test
  had **7 effectively frozen intervals**: long stretches where
  nothing on screen changed, which is why it lost the interim
  Arena to Paint Doodle despite being the richer still image.
  This is the first thing to check in any new build:
  - Every shot MUST have at least one continuously moving element
    for its full duration — a drifting cloud, a swaying skyline,
    a bobbing figure, a pulsing label.
  - Sample pixel change between frames 0.5 s apart in every shot;
    no window may read 0%.
  - If a shot freezes, add motion before rendering — do not ship
    it and hope the viewer does not notice.

## Build pipeline

1. **Script first.** One line per shot, 9 shots for a ~32 s video.
   Shot 1 is the question itself. The last shot is the takeaway,
   in five words or fewer. Show the script as a numbered list and
   wait for a yes before building.
2. **Facts with sources.** Every name, date and number on screen is
   typed exactly as given in the fact list, each with a source.
3. **Build one self-contained HTML file.** No external fonts,
   images or libraries. Inline SVG paper shapes in 3 depth layers
   per scene, palette strictly as above, torn edges, tape strips,
   fluting on backdrops. `window.seek(seconds)` that draws that
   exact moment.
4. **Render** with `vox-render.mjs` (see Shared base spec). The
   Day 1 paper-cutout render finished 778/778 in a single run.
5. **Add narration audio afterwards.** Reuse the existing narration
   mix — do NOT re-record. Mux with ffmpeg; the final file is
   H.264 video + AAC audio.

## Worked Day 1 example — NYC Earthquake

| # | Time | Shot | On screen |
|---|---|---|---|
| 1 | 0.0–4.8 | Question | "A HUGE EARTHQUAKE JUST HIT NEW YORK — BUILDINGS ARE DOWN. HOW DO YOU SURVIVE DAY ONE?" over a kraft skyline with fluting |
| 2 | 4.8–8.3 | The quake | Kraft paper map; "APRIL 5, 2024 / MAGNITUDE 4.8"; "180,000+ / Did you feel it? / REPORTS / FELT FROM VIRGINIA TO MAINE"; "NEW YORK DOES NOT HAVE AN EARLY WARNING SYSTEM". Source: U.S. Geological Survey |
| 3 | 8.3–11.3 | Last time | Paper street; "AUGUST 23, 2011 / MAGNITUDE 5.8 · VIRGINIA"; "STRONG SHAKING STOPPED AFTER ABOUT 5 SECONDS"; "MILLIONS HURRIED OUTSIDE / WASHINGTON, D.C. · NEW YORK CITY · EASTERN CITIES"; "DANGER FROM FALLING BRICKS AND GLASS". Source: U.S. Geological Survey |
| 4 | 11.3–14.3 | 1. DROP | Real person on hands and knees; "1. DROP / DROP DOWN ONTO YOUR HANDS AND KNEES" |
| 5 | 14.3–17.7 | 2. COVER | Whole wood-grain table, person underneath; "2. COVER / COVER YOUR HEAD AND NECK UNDERNEATH A Sturdy Table" |
| 6 | 17.7–20.5 | 3. HOLD ON | Two hands gripping a table leg; "3. HOLD ON / HOLD ON TO YOUR SHELTER UNTIL THE SHAKING STOPS" |
| 7 | 20.5–23.9 | Aftershocks | Paper chart; "EXPECT AFTERSHOCKS / MAIN SHOCK / AFTERSHOCKS / M 4.8 / M 3.1 / M 2.6"; "IF SHAKING STARTS AGAIN — DROP, COVER, HOLD ON". Source: U.S. Geological Survey |
| 8 | 23.9–30.4 | After the shaking | Downed wire + stairs; "30 FEET / DANGER"; "CHECK FOR INJURIES / TREAT ALL WIRES AS live / STAIRS ONLY AFTER SHAKING STOPS — IF TOLD TO LEAVE / EXIT" |
| 9 | 30.4–32.4 | Takeaway | "DROP, COVER, HOLD ON." / "PART ONE" |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Picture stops moving mid-shot (frozen interval) | No continuously moving element in that shot | Add a drifting cloud / swaying skyline / bobbing figure; re-check pixel change in every 0.5 s window |
| Scene reads flat | Layers not separated | Increase drop shadows and parallax between the 3 layers; do not add a 4th layer |
| Fluting missing on a backdrop | Backdrop drawn as flat colour | Add vertical fluting lines to every wide kraft backdrop |
| COVER shot centres the body, not the table | Figure drawn too large / table cropped | Redraw with the whole tabletop in frame and the person clearly underneath it |
| Opening pop-in does not fire | Slot letters not split / timing missed | Check the `slot` split and `data-at`; verify in the MP4, not the HTML |
| Text cut off or overlapping | Card too small for the headline | Shorten the headline or enlarge the card; never shrink type below readable |
| A fact on screen has no source | Fact added during the build | Remove it or add its source to the fact list first |
| Frame has a dead band | Shot content sized for a shorter frame | Rebuild the shot to full 1080x1920 height |

## What it will not do

Invent a fact, a date or a quote. Recreate a real brand's logo
from memory. Claim a trend is caused by one thing — say "one
reason", not "the reason". Use any AI-generated image, video frame
or still. Ship a silent video as finished.

---

# Style 7 — Paint Doodle (hand-drawn rough.js doodles)

A short documentary explainer built as one self-contained HTML
file, then rendered to MP4. Every drawing is code-drawn with
rough.js (handdrawn-code primitives) — sketchy, slightly
imperfect hand-drawn lines, never photoreal, never AI-generated.

This is the code-drawn route to the Paint Explainer look, NOT the
AI-image route: no image generator, no paid image API, no
hand-drawn PNGs from a model. The art is generated from scene
descriptions by rough.js and embedded in the HTML.

**Provenance:** Day 1 test (NYC Earthquake) DONE Nov 28, verified
by eye, all 9 shots, 1080x1920, 32.4 s, 778/778 frames rendered.
Arena rank 7 of 8. Interim Arena (only 2 styles judged): BEAT
Paper Cutout 96–91 — the picture never freezes; everything keeps
moving. Syed watched it: "a lot better", rest of it good — but the
DROP figure must be fixed (see Mandatory fix below).

## Palette (exact — taken from the Day 1 build)

| Swatch | Hex | Use |
|---|---|---|
| Paper | `#FBF7EE` | Backgrounds — white / warm white, never dark |
| Cream | `#F1E6D0` | Secondary backgrounds, buildings |
| Navy | `#14213D` | Outlines, text, ground, night elements |
| Vox red | `#B8312A` | Headlines, marker circles, danger, accents |
| Yellow | `#F2C230` | Sun, lamp, measurement labels |
| Dark gold | `#A68B2E` | Kinetic-text midpoint |
| Skin | `#F6D7B0` | Faces, hands, feet |

Backgrounds are white or pastel — never dark. Other flat bold
colours may appear inside individual doodles (clothes, books,
bricks), always flat fills from the same family — red, yellow,
navy, cream. No gradients, no shadows, no glow.

## Line work

- **Thick black outlines** on every shape — the doodle signature.
  Outlines are hand-drawn wobbly, not ruler-straight.
- **rough.js rendering:** scenes are described as primitives —
  `shape` / `box` / `circle` / `line` / `person` / `sky` / `ground` /
  `room` — and rendered with rough.js at roughness 1.3, bowing 1.0,
  strokeWidth 4. The sketchiness is the style; do not smooth it out.
- **Flat bold colours** inside the outlines, solid fills only.
- **No text inside the art.** All headlines are HTML text over the
  art, never drawn into the doodle.
- **No halftone, no grain, no vignette, no colour fringing.** The
  Day 1 build strips all of those out — a clean white page is the
  look.
- **Red marker circles** (red `#B8312A`, 6 px stroke) highlight
  the key figure in the DROP and COVER shots.
- Bold condensed sans-serif type for headlines. No gradients on
  text, no glow, no bouncing.

## Characters

Hand-drawn doodle people: round skin-tone heads, dot eyes, simple
hair, plain clothes in flat colours. They must read as people at a
glance: head, torso, arms with hands, legs with feet. DROP / COVER
/ HOLD ON per the Figure Rules above — and the Mandatory fix below.

## Text and kinetic type

- Headlines are short — a few words per line, never a paragraph on
  screen. Text is headlines only; the narration carries the detail.
- **Kinetic headlines:** yellow fill fading to charcoal — each
  headline letter cycles through `#F2C230,#A68B2E,#14213D`.
- **Slot-machine pop-ins:** headline lines pop in letter by letter.
  The opening pop-in MUST fire — verify it in the final MP4, do
  not assume it from the HTML. (It did not fire in the Day 1 test
  build as delivered — verify, do not assume.)
- **"30 FEET" and "EXIT" overlays:** large flat labels over the art
  in the after-the-shaking shot.
- **No typewriter effect.** No gradients on text, no glow.

## Motion rules

- **Gentle drift and breathe — smooth, never stepped.** Every
  scene image gets a slow sine drift plus breathing for its whole
  duration: drift ±5 px horizontal, ±4 px vertical (sine, ~0.45 /
  0.32 rad/s, different phase per scene); rotation ±0.35°; scale
  breathing 1.02 ± 0.004. This replaced the stepped shake / fall /
  bob motion of the Vox build entirely — no stepped moves anywhere
  in this style.
- **The picture never freezes.** This is the style's winning trait:
  in the interim Arena it beat Paper Cutout on motion alone,
  because every scene keeps drifting and breathing from the first
  frame to the last. Protect it: never add a static shot, never
  hold a scene still.
- **Pacing:** 9 shots in ~32.4 s. Each shot holds long enough to
  read aloud. Hard cuts between shots; no transitions.
- **Camera:** no camera moves. The frame is fixed; the doodle
  drifts inside it. Full-height frame — no dead band.
- **Loop:** this is a film, not a loop.

## Build pipeline

1. **Script first.** One line per shot, 9 shots for a ~32 s video.
   Shot 1 is the question itself. The last shot is the takeaway,
   in five words or fewer. Show the script as a numbered list and
   wait for a yes before building.
2. **Facts with sources.** Every name, date and number on screen is
   typed exactly as given in the fact list, each with a source.
3. **Describe each scene as rough.js primitives.** One scene
   description per shot (skyline, map, street, DROP figure, room,
   hands, chart, wire, stairs, closing sky) using `shape` / `box` /
   `circle` / `line` / `person` / `sky` / `ground` / `room` with the
   palette above. Keep the scene JSONs in a `scenes/` folder next
   to the build, one file per scene. No text inside the art.
4. **Render the scenes to images with the rough.js handdrawn-code
   renderer** (roughness 1.3, bowing 1.0, strokeWidth 4), one
   PNG/SVG per scene, and embed them in the HTML. (In the Day 1
   test the scenes were rendered to PNG at 2x and downscaled to
   1x, then embedded as base64 data URIs.)
5. **Build one self-contained HTML file.** No external fonts,
   images or libraries. Navy shots become paper shots; strip
   halftone, grain, vignette and fringing. Add the red marker
   circles (DROP, COVER) and the "30 FEET" / "EXIT" overlays.
   Kinetic headlines, timings and text are unchanged from the
   script. `window.seek(seconds)` draws that exact moment, with
   the sine drift + breathe motion applied to every scene image.
6. **Render** with `vox-render.mjs` (see Shared base spec). The
   Day 1 paint render finished 778/778 in a single run.
7. **Add narration audio afterwards.** Reuse the existing narration
   mix — do NOT re-record. Mux with ffmpeg; the final file is
   H.264 video + AAC audio.

## Mandatory fix — the DROP figure (Syed's verdict, Nov 28)

Syed watched the Day 1 test: **"a lot better", rest of it good —
BUT the DROP figure is still wrong: when it says "drop down on
your knees" it looks like a strange table, not a person.**

The test build's DROP was a horizontal navy torso bar with a skin
head circle at one end and stick limbs — at a glance it read as
furniture. **Do not reuse that figure. Every new build must redraw
DROP from scratch as an unmistakable person, per the Figure Rules
above** — short angled torso, separated face with hair and eye,
both arms visible reaching down with hands flat on the ground,
both legs visible with knees on the ground and feet behind. The
figure's silhouette must read as "person on hands and knees" in a
1-second glance at thumbnail size. Eye-check the DROP shot at full
size AND at thumbnail size before rendering the full video. This
fix is mandatory, not optional. A build that ships the test's DROP
figure is a failed build.

## Worked Day 1 example — NYC Earthquake

| # | Time | Shot | On screen |
|---|---|---|---|
| 1 | 0.0–4.8 | Question | "A HUGE EARTHQUAKE JUST HIT NEW YORK — BUILDINGS ARE DOWN. HOW DO YOU SURVIVE DAY ONE?" over a doodle skyline (paper background, navy headline) |
| 2 | 4.8–8.3 | The quake | Doodle east-coast map; "APRIL 5, 2024 / MAGNITUDE 4.8"; "180,000+ / Did you feel it? / REPORTS / FELT FROM VIRGINIA TO MAINE"; "NEW YORK DOES NOT HAVE AN EARLY WARNING SYSTEM". Source: U.S. Geological Survey |
| 3 | 8.3–11.3 | Last time | Doodle street, five hurrying figures; "AUGUST 23, 2011 / MAGNITUDE 5.8 · VIRGINIA"; "STRONG SHAKING STOPPED AFTER ABOUT 5 SECONDS"; "MILLIONS HURRIED OUTSIDE / WASHINGTON, D.C. · NEW YORK CITY · EASTERN CITIES"; "DANGER FROM FALLING BRICKS AND GLASS". Source: U.S. Geological Survey |
| 4 | 11.3–14.3 | 1. DROP | REDRAWN real person on hands and knees, red marker circle; "1. DROP / DROP DOWN ONTO YOUR HANDS AND KNEES" |
| 5 | 14.3–17.7 | 2. COVER | Whole doodle table (fully in frame), person underneath, red marker circle; "2. COVER / COVER YOUR HEAD AND NECK UNDERNEATH A Sturdy Table" |
| 6 | 17.7–20.5 | 3. HOLD ON | Two doodle hands gripping a table leg; "3. HOLD ON / HOLD ON TO YOUR SHELTER UNTIL THE SHAKING STOPS" |
| 7 | 20.5–23.9 | Aftershocks | Doodle chart; "EXPECT AFTERSHOCKS / MAIN SHOCK / AFTERSHOCKS / M 4.8 / M 3.1 / M 2.6"; "IF SHAKING STARTS AGAIN — DROP, COVER, HOLD ON". Source: U.S. Geological Survey |
| 8 | 23.9–30.4 | After the shaking | Doodle wire + stairs; "30 FEET / DANGER / EXIT"; "CHECK FOR INJURIES / TREAT ALL WIRES AS live / STAIRS ONLY AFTER SHAKING STOPS — IF TOLD TO LEAVE" |
| 9 | 30.4–32.4 | Takeaway | "DROP, COVER, HOLD ON." / "PART ONE" |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| DROP reads like a table, not a person | Long horizontal torso bar, head as a detached circle | Redraw per the Mandatory fix / Figure Rules; check at thumbnail size |
| COVER shot centres the body, not the table | Figure drawn too large / table cropped | Redraw with the whole tabletop in frame and the person clearly underneath it |
| Picture stops moving | Drift/breathe motion not applied to a scene image | Apply the sine drift + breathe to EVERY `.art` image; re-check pixel change |
| Background goes dark | A navy shot survived the paper conversion | Convert every shot to paper/cream; no navy backgrounds in this style |
| Halftone / grain visible | Vox chrome not stripped | Remove halftone, grain, vignette and fringe elements from the HTML |
| Opening pop-in does not fire | Slot letters not split / timing missed | Check the `slot` split and `data-at`; verify in the MP4, not the HTML |
| Text cut off or overlapping | Card too small for the headline | Shorten the headline or enlarge the card; never shrink type below readable |
| A fact on screen has no source | Fact added during the build | Remove it or add its source to the fact list first |
| Frame has a dead band | Shot content sized for a shorter frame | Rebuild the shot to full 1080x1920 height |

## What it will not do

Invent a fact, a date or a quote. Recreate a real brand's logo
from memory. Claim a trend is caused by one thing — say "one
reason", not "the reason". Use any AI-generated image, video frame
or still — that would break the no-AI-label standing rule. This
includes the AI-image route of the separate
`doodle-explainer-video` skill: this skill is the code-drawn
rough.js route only. Ship a silent video as finished.

---

# Style 8 — Textured Stickman (serious stick-figure instructor)

The Vox Disaster Series told by a stick figure. A small hand-drawn
character — round cream head, dot eyes, black cap, olive smock —
moves gently through muted, paper-grained scenes while huge
headlines carry the facts. Serious tone: this is survival guidance,
not a joke video. The figure is small; the information is big.

**Provenance:** Arena rank 8 of 8 — last place in the bracket, but
a finished, verified, publishable style: Day 1 tested clean, all 9
shots, and the user ordered a skill for it anyway. Build it exactly
as specified here; do not "improve" it into a different style.
Reference: YouTube video `nrjLXVyAK_k` — "How to Make Stickman
Animation with AI 100% FREE" (Jacksons AI, 77.3K subs, 8:57, 13K
views, posted Nov 18, 2026). It is a **tutorial, not a story
video**; the demo inside is a 30-second Mona Lisa theft retelling.
Study the *look* of that demo — the figure, the texture, the
framing — not its subject, not its script. Syed shared it Nov 28
saying the style looked pretty good.

**Note:** this is the Vox series stickman — it is NOT the Good
Enough stick-figure NYC earthquake movie (a separate project).
The Vox series rule "no stick figures" from Nov 27 was about the
original Vox v2 drawings; the Arena test and the skill order
superseded it for this style only.

## The character sheet (draw this figure, no other)

The figure is a fixed symbol, reused in every shot. From the Day 1
build file (`transform.py` character sheet):

- **Head:** round, warm cream (`#F5EDD8`), thick dark outline
  (stroke-width 4 on the standing figure, 6 on close-ups), radius
  23 on an 80x200 viewBox.
- **Eyes:** two dots (`r=3`), no pupils, no eyebrows.
- **Mouth:** one tiny smile arc.
- **Cap:** black cap — a curved cap crown over the top of the head
  plus a straight brim bar across the forehead.
- **Body:** stick limbs, thick dark outlines (`stroke-width 4`,
  round linecaps): torso line, two arm lines, two leg lines.
- **Smock:** olive (`#7A7A52`) smock over the torso — a rounded
  tunic shape from shoulders to hips, dark outline.
- **Poses are drawn per shot, same figure:** standing, hurrying,
  on hands and knees (DROP: body horizontal, head left, limbs as
  thick lines, cap and dot eyes kept), crouched under a table
  (COVER), hands gripping a table leg (HOLD ON: hands only, thick
  outlines).
- The figure never changes design between shots. If a pose needs a
  new limb arrangement, draw the new pose from the same sheet —
  same head, same cap, same smock, same stroke weight. **The
  Figure Rules still apply**: the DROP pose must read as a person
  on hands and knees at a glance — if the stick pose reads as a
  table or a blob, redraw the pose from the sheet with distinct
  bent limbs; do not ship a silhouette.

## Palette (hex codes measured from the Day 1 build file)

| Role | Hex | Notes |
|---|---|---|
| Charcoal-brown (dark ground / ink) | `#3A3630` | Replaces navy; all outlines and dark grounds |
| Warm cream (paper / head) | `#F5EDD8` | Page ground and the figure's head |
| Muted brick red | `#A34A3A` | Danger / accent, replaces signal red |
| Muted ochre | `#D9B45B` | Highlights, replaces bright yellow |
| Beige | `#E8DCC3` | Cream backgrounds |
| Olive (smock) | `#7A7A52` | The figure's smock |
| Dark olive | `#8A7D4F` | Minor fill tone |
| Dusty blue (wash) | `#7A8FA3` | Watercolour wash tint — low-opacity washes only |

Muted throughout: beige / grey-brown / olive / dusty blue / warm
cream. Nothing saturated, nothing neon. The red is brick, the
yellow is ochre.

## Line work and texture

- **Thick black outlines** on everything — figure, props, table,
  chart. Outlines are the style; thin lines read as a different
  style.
- **Paper / watercolour grain:** SVG turbulence noise overlay,
  `opacity:.16`, `mix-blend-mode:multiply` — heavier grain than
  the vector styles; the texture is part of the look. Soft
  watercolour washes (dusty blue, ochre) at low opacity behind
  scenes.
- Torn-paper card edges are kept in this style (unlike Flat Vector
  Explainer, which removed them): cards carry the rough torn edge.
- Soft vignette, faint halftone at low opacity.
- Headlines huge, bold, condensed sans (Arial Narrow /
  HelveticaNeue-CondensedBold / Franklin Gothic Medium, weight 900),
  cream on charcoal or charcoal on cream, ochre for the key phrase.
  **Headlines are real HTML text**, never baked into an image.

## Opening (the signature frame)

- **Opening = illustrated scene in a rounded inset on black + huge
  white headline.** The first shot opens on a charcoal-black frame;
  the illustrated scene sits inside a rounded-corner inset (36 px
  radius, thin cream outline) in the lower part of the frame; the
  huge white headline fills the black space above it.
- The series tag reads `DAY 1` (muted beige pill), not a
  broadcaster watermark.

## Tone

**Serious.** The figure is simple; the subject is not funny. No
gags, no slapstick, no exaggerated takes, no cute asides. The
stickman is a calm instructor, not a comedian.

## Motion rules

- **Gentle, limited movement.** Small drifts, small bobs, slow pans
  — the figure moves like a hand-drawn character, not a vector
  puppet. Nothing fast, nothing bouncy, nothing frantic.
- **Something is always moving**, but quietly: a slow camera drift
  on the scene, a headline stepping in, a small figure motion.
  Never a frozen frame.
- **Hard cuts** between shots on the narration beat.
- **New element ~every 3 s** — a stepped reveal (`data-at`
  timestamps) lands a new card, label, or figure about every
  3 seconds, synced to the narration.
- **Opening pop-in must fire** on frame one.
- Target feeling (Syed, Nov 28): *"not a lot going on, but
  everything is moving; the colors are absolutely beautiful; the
  animation makes users feel comfortable."* Calm and gentle — the
  stickman version of that feeling is quieter still.

## Build pipeline (exact)

One self-contained HTML file per episode, code-drawn SVG + CSS +
JS. No image files, no AI stills, no video clips. **Render took
~70 minutes for Day 1** (shared cell loaded by a concurrent Arena
run) — budget accordingly and do not run two heavy renders at once.

```
day-XX-<slug>/
  index-textured-stickman-vertical.html  # single self-contained file, 1080x1920
  narration.wav                         # supplied separately; NOT part of the skill
  → vox-render.mjs → day-XX-<slug>-vertical.mp4
```

1. **Start from the character sheet.** Define the figure once as
   an SVG `<symbol id="person">` (head, cap, dot eyes, smile,
   smock, limbs per the sheet above) and reuse it in every shot
   with `<use>`. Draw per-shot poses (DROP on hands and knees,
   COVER crouched, HOLD ON hands) as separate inline SVG groups
   from the same sheet — same head, cap, smock, stroke weight.
2. **Apply the palette** as a strict swap over the base layout:
   navy `#14213D` → charcoal-brown `#3A3630`; signal red
   `#B8312A` → brick `#A34A3A`; yellow `#F2C230` → ochre
   `#D9B45B`; paper `#FBF7EE` → cream `#F5EDD8`; cream `#F1E6D0`
   → beige `#E8DCC3`; mid gold `#A68B2E` → dark olive `#8A7D4F`.
   Shadow alphas follow the same swap.
3. **Build the opening** as the rounded-inset scene on black +
   huge white headline. Keep the scene inside the inset; the
   headline owns the black space.
4. **Draw every scene as inline SVG** inside its shot. Flat muted
   fills, thick outlines, grain + wash overlays per shot.
5. **Kinetic headlines as real text** over the SVG, stepped on
   `data-at` timestamps synced to the narration.
6. **Seekable page:** `window.seek(t)`; all animation a pure
   function of `t`. Keep the base timings and kinetic JS intact
   when restyling — only the art, palette, and character change.
7. **Render** with the shared renderer (see Shared base spec).
8. **Render queue: 2 slots, cooperative** — never `pkill`, never
   force a slot. A render interrupted by a restart resumes from
   surviving frames.
9. **Narration reuse:** the same narration audio is reused across
   style tests of the same day. No audio files are included in
   this skill.

## Label-safe rule — copy the GRAMMAR, not the generator

The reference video is literally titled "How to Make Stickman
Animation **with AI**". This skill does the opposite of that title:

- **Hand / code-designed character sheet + asset library.** The
  figure is drawn in SVG from the sheet above, by hand, once —
  then reused.
- **Code-built animation.** Motion is CSS/JS transforms on the
  drawn SVG, rendered frame by frame. No generated video anywhere.
- **Headlines as real text.** No rendered text images, no AI
  typography.
- **AI stills only as private reference, NEVER as published
  frames.** An AI image may be looked at while designing a pose or
  a scene, the way a photo reference is looked at. It must never
  appear in the published video — not as a frame, not as a
  background, not traced pixel-for-pixel into a "drawing". If a
  scene cannot be drawn by hand in SVG, simplify the scene; do not
  substitute a generated still.
- This is what makes the style publishable WITHOUT an AI label.
  Break this rule and the style loses the one property that
  justifies it.

## Worked Day 1 example — NYC Earthquake

| Shot | Time | Visual | Headline / fact |
|---|---|---|---|
| S1 | 0.0–4.8 s | Rounded-inset illustrated skyline on black, huge white headline above | "HOW DO YOU SURVIVE DAY ONE?" |
| S2 | 4.8–8.3 s | Map card, East Coast, red star at NYC | APRIL 5, 2024 · magnitude 4.8 · **180,000+** felt it, VIRGINIA TO MAINE |
| S3 | 8.3–11.3 s | Street, stick figures hurrying away from buildings | 2011 — MILLIONS HURRIED OUTSIDE |
| S4 | 11.3–14.3 s | Stickman on hands and knees (head left, body right, thick outlines) | **DROP** |
| S5 | 14.3–17.7 s | Whole sturdy table, stickman crouched underneath | **COVER** — COVER YOUR HEAD AND NECK UNDERNEATH A STURDY TABLE |
| S6 | 17.7–20.5 s | Two hands gripping a table leg | **HOLD ON** |
| S7 | 20.5–23.9 s | Seismograph chart, red spike + smaller aftershock spikes | EXPECT **AFTERSHOCKS** |
| S8 | 23.9–30.4 s | Leaning pole, sagging wire, stairs | Stay **30 FEET** from wires · STAIRS ONLY AFTER SHAKING STOPS |
| S9 | 30.4–32.4 s | Calm skyline | Takeaway: **DROP · COVER · HOLD ON** |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Figure looks like a different character | Pose redrawn from scratch | Rebuild the pose from the `<symbol id="person">` sheet — same head, cap, smock, stroke weight |
| DROP reads as a blob | Silhouette/capsule figure | Draw the full stickman on hands and knees, cap and dot eyes kept, distinct bent limbs per the Figure Rules |
| COVER person invisible | Figure hidden behind table art | Draw the crouched figure visibly under the table, head and cap showing |
| Outlines too thin | Stroke weight dropped in a restyle | Thick outlines everywhere (4 on the figure, 6 on close-ups) — thin lines are a different style |
| Palette too bright | Original Vox red/yellow not swapped | Apply the full palette swap — brick `#A34A3A`, ochre `#D9B45B`, charcoal `#3A3630` |
| Grain missing / too clean | Grain overlay dropped | Grain `opacity:.16`, multiply — the texture is part of the look |
| Render takes ~70 min | Heavy cell / concurrent renders | Expected under load. Do not run two heavy renders at once; let the queue wait politely |
| A generated still slipped into the file | Reference image embedded instead of drawn | Remove it. Redraw the scene in SVG. AI images are private reference only, never published frames |
| Render killed mid-way | Restart / queue contention | Re-run the same command; it resumes from surviving frames |

## What it will not do

No AI-generated frames, no AI stills as published frames, no LTX /
Qwen / Flow video, nothing photoreal. No second character design
— one figure, one sheet, every shot. No thin outlines, no
saturated colors, no neon. No gags, no slapstick, no cute asides —
tone stays serious. No text-only shots, no frozen shots, no
placeholder audio. It does not write the narration or source the
facts.

---

# Style 9 — ZackD Films (soft clay 3D — REJECTED for the Vox series)

Soft 3D-render characters, warm bokeh, cinematic close-ups — the
character-driven explainer style. A person you can read at a glance:
simple rounded features, matte clay-like skin and clothing, a close
shallow-focus camera that keeps the subject large in frame.

**Provenance:** #10 of the 10 Claude animation styles, also called
Explainer 3D. Prompt pack:
https://resources.aisavvyfounders.com/animations (via the Viral
Mentors TikTok https://www.tiktok.com/t/ZPNHufUXF/). The pack's
base spec: single self-contained HTML file (inline CSS + JS, no
external libraries or images), looping animation, 9:16 vertical
1080x1920, subject large and near centre, primary + secondary
motion, 2–3 parallax background layers, seamless 4–6 s loop, SVG or
canvas, 60 fps `requestAnimationFrame`, no UI controls, text only
as short headlines.

**⚠️ STATUS — REJECTED. Day 1 test (NYC Earthquake) DONE Nov 30
— final MP4 rendered, muxed, ffprobe-verified, all 9 shots
verified by eye from the final MP4 (9/9 PASS, DROP / COVER /
HOLD ON all pass), 1080x1920, 32.4 s (`day1-zackd-vertical.mp4`).
Then Syed REJECTED it the same day (Nov 30) and asked for the
design to be changed completely, not just tweaked. ZackD is OUT
for the Vox Disaster Series. Days 2–10 are on hold pending a new
direction. Do NOT rebuild Days 2–10 in ZackD, and do NOT pitch
ZackD as the Vox series style.** Use this section for other
character-driven explainers only when explicitly asked for ZackD
by name.

Why it was picked for the test in the first place: Flat Vector
(#6 in the pack) was already the Arena winner and the 10-day
rebuild was done in it, so reusing it would just repeat that
video. ZackD was the only style built for character-driven
explainer storytelling, and it fixed the figure problem that broke
every other style — DROP, COVER and HOLD ON had all failed before
because the person did not read as a person.

## Background

From the prompt pack, verbatim:

- Warm brown-to-tan radial gradient: `#c79a72` centre to `#5a3a24`
  edges.
- Large soft bokeh circles drifting, plus a vignette.

As built in the Day 1 test, the warm field also uses `#4a2e1a`
(deep warm brown), `#fdf3e3` (warm cream), `#eed7ae` (pale tan),
`#e8c193` / `#f7e3c2` (warm highlights), `#d9b184` (warm wood
floor tone) and `#e8a33d` (warm amber). Do not invent other hex
codes.

## Forms, line work and shadows

- Smooth rounded shapes with gentle gradients to suggest 3D
  (skin, clay-red, navy and wood gradients in the build).
- Soft shadows where forms overlap.
- **NO outlines** on the clay figures — strokes were stripped on
  filled shapes in the DROP / COVER / HOLD ON shots and on the
  person symbol. Feature lines are kept only where they are
  features, not outlines: smile, knuckle creases, seismograph
  trace, wire, window bars.
- A soft elliptical contact shadow under the subject.
- If a figure gains a hard outline, it has left this style.

## Characters

- Simple rounded features, matte clay-like skin and clothing.
- Same person throughout: skin head, red cap, navy top with red
  stripe — so the viewer follows one person through the whole
  story.
- Character continuity matters more here than in any flat style:
  the same cap, the same top, the same skin tone in every shot.
- Figures must read as people at a glance — under the Figure
  Rules above. That is the style's whole job.

## Camera

- Close, shallow-focus camera: keep the subject large in frame.
- Add a slow push-in (in the Day 1 build: camera drift 1 → 1.05
  plus pan, as in the Flat Vector Explainer rebuild).
- Shot 1 gains a large clay character in the foreground — the
  close-up is the opening image, not a wide establishing shot.
  (Story file suggested a living-room close-up; the build kept the
  skyline so the headline's subject is in frame, with a large clay
  character added in the foreground.)

## Text

- Text only as short headlines. No paragraphs, no body copy.
- Headlines pop in at the shot start (letter by letter in the Day
  1 build — at t=0 only "A" is visible, at t=0.2 "A HUGE", full
  headline settled by t=2.4). The opening pop-in must fire.

## Motion rules

- Weighty, eased motion, like a short educational "what happens
  if" film. Nothing snappy, nothing stepped, nothing jerky.
- Primary motion per shot: one clear action (the character
  dropping, the ground rippling, the trace drawing itself, the
  figure walking down the stairs).
- Secondary motion: bokeh drifting behind, soft breathing of
  shapes, slow push-in. Warm and calm, never busy.
- Loop: each scene element loops seamlessly over 4–6 s with no
  visible jump (base-spec rule).
- Freezes: never leave a shot fully static — bokeh and the
  push-in keep every shot alive even when the character holds still.

## Build pipeline

Code-drawn only. Single self-contained HTML file, SVG/canvas, no
AI stills, no LTX / Qwen / Flow frames, nothing photoreal. That is
what makes the output label-safe — IF kept clearly clay /
illustrated. Do not push it toward photorealism; that would break
the hard rule (publishable WITHOUT an AI label) and is the fastest
way to get a build rejected.

1. **Base:** the Day 1 test was built by transforming the Flat
   Vector Explainer series rebuild
   (`index-flat-vector-explainer.html`) — same 9 shots, same
   timing, same headlines, same narration mix, only the visual
   style changes, so narration sync is preserved exactly. For a
   new day, start from that day's Explainer rebuild (or the
   equivalent proven geometry) and restyle it; do not start from
   a blank page.
2. **Restyle to ZackD:** warm radial-gradient background +
   drifting bokeh + vignette; rounded shapes with gentle
   gradients; strip outlines on clay figures (keep feature lines
   only); recolour figures to clay skin / clay red / navy; add
   soft elliptical contact shadows; add a large clay character in
   the foreground of Shot 1; keep the subject large in frame with
   a slow push-in.
3. Write one single self-contained HTML file — inline CSS + JS, no
   external libraries, no external images. Draw everything with
   SVG or canvas. Smooth 60 fps with `requestAnimationFrame`.
   Set `window.__vox = { duration: 32.4 }` and implement a
   seekable `window.seek(t)`.
4. Structure: 9 shots, vertical 1080x1920, ~32.4 s. Shot timings
   Day 1: S1 0–4.8, S2 4.8–8.3, S3 8.3–11.3, S4 11.3–14.3,
   S5 14.3–17.7, S6 17.7–20.5, S7 20.5–23.9, S8 23.9–30.4,
   S9 30.4–32.4. Each shot a `.shot` element with `data-start` /
   `data-end`.
5. Narration: reuse the existing mix for the day. Do NOT re-record.
6. Render with `vox-render.mjs` (see Shared base spec), mux with
   ffmpeg. 778 frames at 24 fps. 2-slot cooperative queue — never
   kill render processes, never bypass the queue. (Day 1 note: the
   full render ran slow — ~10–24 s/frame — because the machine
   was saturated by concurrent work, not because of the page. Do
   not "fix" the page for machine contention.)
7. Verify (see Verification checklist below) before calling
   anything done.

## Worked Day 1 example — NYC Earthquake, 9 shots, 32.4 s

| # | Shot | Time | What happens (ZackD) | Headline / on-screen text |
|---|---|---|---|---|
| 1 | Question | 0–4.8 s | Close-up, slow push-in on the clay character in a warm room as it starts to shake; bokeh drifts behind | A HUGE EARTHQUAKE JUST HIT NEW YORK |
| 2 | 2024 proof | 4.8–8.3 s | Map in soft 3D: epicenter star pulses, ground ripples out; character looks at phone, calm | APRIL 5 2024 / MAGNITUDE 4.8 / 180,000+ FELT IT / VIRGINIA TO MAINE |
| 3 | 2011 turn | 8.3–11.3 s | Street scene, soft rounded buildings swaying, small clay figures hurrying outside in a line; warm light, long soft shadows | MILLIONS HURRIED OUTSIDE — THAT WAS THE DANGER (2011 quake, magnitude 5.8, Virginia) |
| 4 | DROP | 11.3–14.3 s | Character drops to hands and knees — face, red cap, hand and both feet on the floor, all clearly visible; slow push-in; red pill pop-in | 1. DROP |
| 5 | COVER | 14.3–17.7 s | Whole table in frame, lamp on top, tabletop and both legs visible; character readable underneath — head, cap, eye, smile, arm and hand on the floor, knees; table is the hero | 2. COVER |
| 6 | HOLD ON | 17.7–20.5 s | Hands only: two fingered hands gripping one real table leg, tabletop edge and whole leg visible; no abstract shapes, no giant T | 3. HOLD ON |
| 7 | Aftershocks | 20.5–23.9 s | Seismograph trace draws itself in soft 3D; ground waves ripple under the character, who stays covered | EXPECT AFTERSHOCKS |
| 8 | Wires + stairs | 23.9–30.4 s | Pole with a sagging wire and a spark, character standing well back at a distance; then stairs with an EXIT sign and the character walking down, not the elevator | STAY 30 FEET BACK / USE THE STAIRS |
| 9 | Takeaway | 30.4–32.4 s | Calmed room, warm sun and bokeh return; three-part card builds: DROP, COVER, HOLD ON | DROP. COVER. HOLD ON. / NYC · DAY ONE |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| DROP arm reads as a dark pillar / table leg | Down arm recoloured dark (navy→brown remap) | Recolour the arm and forearm to the skin gradient — a bare skin arm, hand on the floor |
| Floor reads as an empty pale stripe | Floor rect too pale across the full width | Recolour to a warm wood tone (`#d9b184` in the Day 1 fix) so it reads as a floor |
| Figures gain hard outlines | Outline stripping missed a shape | Strip strokes on all filled clay shapes; keep feature lines (smile, knuckles) only |
| Result drifts toward photoreal / real 3D footage | Gradients too smooth, lighting too realistic, detail too fine | Push back toward clay: simplify features, flatten gradients, keep it clearly illustrated — or stop and flag it, do not ship it |
| Epicenter star overlaps a map label | Pre-existing in the base geometry | Accept only if the label stays fully readable; otherwise nudge the star |
| Render very slow | Machine contention (concurrent renders), not the page | Wait for the queue; do not rewrite the page to chase render speed |

## What it will not do

It will not be the Vox Disaster Series style. Syed rejected the
Day 1 test and asked for the design to be changed completely.
ZackD is OUT for that series; Days 2–10 are on hold. Do not
rebuild them in ZackD. It will not go photoreal. It will not use
AI stills, AI video frames, or photorealistic imagery. It will not
work as a wide, busy, multi-panel style: panels chop the vertical
frame and clutter the short headlines (that is why Comic Art lost
to it as a runner-up), and outline-only figures risk the
DROP-reads-as-a-table failure (why Glow Sketch lost).

---

# Style 10 — Pixel Art (retro 8-bit / 16-bit game)

Animate a disaster-survival lesson as a retro 8-bit / 16-bit
side-scrolling game: chunky pixels, a hard-banded palette, a
stepped sprite hero, and a game HUD. The viewer should read
"game" in the first second — and still read the survival lesson
clearly.

Source: style #1 of the 10 Claude animation styles prompt pack
(https://resources.aisavvyfounders.com/animations) plus the shared
base spec from that pack. This skill adapts that loop-animation
prompt to a ~32.4 s, 9-shot, narrated vertical video.

**Provenance:** Nov 30, 2026 — **Day 1 test DONE, 32.4 s,
1080x1920 H.264 + AAC, 9/9 shots verified by eye** (DROP/COVER/
HOLD ON all pass, opening pop-in firing, no AI stills). Syed
picked Pixel Art on Nov 30 after asking for the Day 1 design to be
changed completely (the ZackD Films test was rejected the same day;
ZackD is out). This is a Day 1 test only. Days 2–10 do NOT rebuild
in Pixel Art unless Syed picks it after watching Day 1. The
finished Flat Vector Explainer 10-day rebuild stays as-is.

## Palette

- **Limited palette of about 12 colours.** The source prompt pack
  does not fix hex values for Pixel Art — no hex is specified here
  because none was given. Pick one fixed 12-colour palette per
  build (sky, ground, building, skin, red cap, navy top, accent,
  HUD, text, shadow, highlight, spark) and record the exact hex
  values in that build's `NOTES.md` so later shots and days stay
  consistent.
- **Gradients only as 3–4 hard colour bands.** No smooth gradients
  anywhere — a sky is 3–4 flat horizontal bands, a sun is a
  hard-band square. If a gradient looks smooth, it is wrong.

## Line work and rendering

- Render on a **low-res canvas (about 135x240)** and scale up with
  `image-rendering: pixelated` so every pixel is a crisp square.
  Blurry or anti-aliased pixels are a defect — check the upscaled
  frame by eye.
- Everything is drawn in code (HTML/canvas, SVG where it helps).
  No external images, no AI stills, no LTX/Qwen/Flow frames,
  nothing photoreal. That is what keeps the video publishable
  WITHOUT an AI label.

## Characters

- **One character throughout:** the same pixel sprite in every
  shot — skin head, **red cap**, navy top with red stripe — so the
  viewer follows one person through the whole quake.
- **The sprite must be LARGE: at least 40% of frame height.** This
  is the style's main risk — pixel figures are chunky by design,
  and a small sprite turns DROP / COVER / HOLD ON into unreadable
  blobs.
- Figure shots (DROP, COVER, HOLD ON) are **full-scene close-ups
  with no competing HUD clutter** in the scene area. The HUD stays
  in the top bar only during those shots.
- DROP / COVER / HOLD ON per the Figure Rules above — in pixels:
  face, red cap, hand, and both feet visible on the floor; whole
  table as the hero under COVER; just two hands on one whole leg
  for HOLD ON.

## Text and HUD

- A **game HUD in a pixel font** across the top: "DAY 1" left, a
  score/counter centre, **3 pixel hearts** right.
- Counters tick up **only where the facts support them** (180,000+
  felt reports, MAG 4.8). Never invent a ticking number.
- Headlines are short, in pixel font, fully readable at 1080x1920
  after the pixelated upscale. Opening headline pops in letter by
  letter.
- Optional coin, power-up, or 'LEVEL UP' pop to sell the game feel
  — **NEVER on DROP, COVER, or HOLD ON shots.** A single 'LEVEL
  UP'-style pop is allowed only on the final takeaway card, if at
  all. Tone is a survival lesson, not a joke.

## Background

- A pixel environment that suits the subject (NYC skyline, street,
  room interior) with **tiny twinkling/flickering pixel details**
  (windows, stars, sparks).
- 2–3 parallax background layers moving at different speeds, per
  the shared base spec.

## Motion rules

- **Sprite: 4–6 stepped frames at about 12 fps.** Stepped, not
  smooth — the choppiness is the style.
- **Background scrolls smoothly** underneath the stepped sprite.
  That contrast (stepped character, smooth world) is the signature
  of the look; if both move smoothly it reads as Flat Vector, not
  Pixel Art.
- Primary motion (the subject's main action) plus secondary motion
  (idle bob, blinking, particles, flicker).
- Seamless loop per scene where the base spec calls for it; for the
  narrated video, each shot plays its own loop for its shot
  duration and cuts hard to the next shot.
- No UI controls. Text only as short headlines (plus the HUD).
- Camera: mostly static per shot with smooth background scroll;
  slow push-in is acceptable on the takeaway only. No shake — ever.

## Build pipeline

Single self-contained HTML file, rendered to MP4. No audio files
are included in this skill; narration is reused from the existing
mix.

1. **Write the source HTML** — one self-contained file (inline CSS
   + JS, no external libraries or images), 9:16 vertical
   1080x1920, scaled to fit the viewport and centred. Subject
   large and near centre. Implement `window.seek(t)` so the
   renderer can jump to any time.
2. **Render with vox-render.mjs** — the shared renderer (see
   Shared base spec). It is a generic seekable-HTML-to-MP4
   renderer with a **cooperative 2-slot queue**: at most 2 renders
   run at once; if both slots are busy it waits politely. **Never
   pkill render processes** and never run a second render around
   the queue.
   ```bash
   node ~/workspace/custom-skills/mma-animation/scripts/vox-render.mjs index-pixelart.html --out day1-pixelart-vertical-silent.mp4 --w 1080 --h 1920 --fps 24 --dur 32.4
   ```
3. **Add the narration mix** (ffmpeg, mux the existing `mix.wav` —
   do NOT re-record) to produce the final MP4 with audio.
4. **Extract one mid-shot frame per shot** from the final MP4 into
   `frames-final/` for the eye-check.
5. **Verify** (see Verification checklist) before calling anything
   done.

Output layout per build (relative paths inside the build folder):

```
day-01-nyc-earthquake-pixelart/
  index-pixelart.html            source
  day1-pixelart-vertical.mp4     final (H.264 + AAC)
  day1-pixelart-vertical-silent.mp4
  NOTES.md                       palette hex, decisions, fixes
  frames-final/                  one mid-shot frame per shot
  render log
```

## Worked Day 1 example — NYC Earthquake, ~32.4 s, 9 shots

Reuse the existing Day 1 narration mix (Helio avocado_v2:MAI_03,
32.4 s, from `day-01-nyc-earthquake-explainer/mix.wav`). Do NOT
re-record. Same facts, same 9-shot structure as the Flat Vector
Explainer rebuild. HUD top bar throughout: "DAY 1" left,
score/counter centre, 3 pixel hearts right.

| # | Shot | Time | What happens (Pixel Art) | Headline / HUD |
|---|---|---|---|---|
| 1 | Question | 0–3.5 s | Pixel NYC skyline, sun as a hard-band square, buildings shake in stepped frames. Big pixel sprite character in foreground, looking up. Headline slot pop-in, letter by letter, pixel font. | A HUGE EARTHQUAKE JUST HIT NEW YORK |
| 2 | 2024 proof | 3.5–7 s | Pixel map of the US East Coast, epicenter star blinking, ripple squares spreading. Counter ticks up. | APRIL 5 2024 / MAGNITUDE 4.8 / 180,000+ / FELT FROM VIRGINIA TO MAINE |
| 3 | 2011 turn | 7–11 s | Pixel street, 5 chunky sprite figures hurrying outside in a line, buildings swaying in stepped frames. | MILLIONS HURRIED OUTSIDE — THAT WAS THE DANGER |
| 4 | DROP | 11–15 s | **Figure shot, large sprite.** Character drops to hands and knees — face, red cap, hand and both feet on the pixel floor, all clearly visible. No HUD clutter in the scene area. Red pill pop-in. | 1. DROP |
| 5 | COVER | 15–19 s | **Figure shot.** Whole pixel table in frame, lamp on top, tabletop and both legs visible. Character readable underneath — head, cap, eye, arm and hand on the floor, knees. Table is the hero. | 2. COVER |
| 6 | HOLD ON | 19–22 s | **Figure shot, hands only.** Two pixel hands gripping one real table leg, tabletop edge and whole leg visible. No abstract shapes. | 3. HOLD ON |
| 7 | Aftershocks | 22–25 s | Pixel seismograph trace draws itself in stepped blocks, ground waves ripple under the character, who stays covered. | EXPECT AFTERSHOCKS |
| 8 | Wires + stairs | 25–29 s | Pixel pole with a sagging wire and a spark (flickering pixels), character standing well back; then pixel stairs with an EXIT sign and the character walking down, not the elevator. | STAY 30 FEET BACK / USE THE STAIRS |
| 9 | Takeaway | 29–32.4 s | Calmed pixel skyline, sun, birds as 2-frame pixel sprites. Three-part card builds: DROP, COVER, HOLD ON. | DROP. COVER. HOLD ON. / NYC · DAY ONE |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Figure shots unreadable | Sprite too small; pixel chunkiness eats the pose | Enlarge sprite to ≥40% of frame height; make shots 4–6 full-scene close-ups; strip HUD clutter from the scene area |
| Looks like smooth vector, not pixel art | Background and sprite both moving smoothly, or anti-aliased upscale | Keep sprite stepped at ~12 fps against a smooth-scrolling background; verify `image-rendering: pixelated` is applied and the canvas is really low-res (~135x240) |
| Smooth gradient sneaks in | Sky/sun drawn with a CSS gradient | Replace with 3–4 flat bands; audit every fill |
| Reads as a joke, not a lesson | Coin / power-up gag on a safety shot | Remove it from shots 4–6; 'LEVEL UP' only on the takeaway card, if at all |
| Headline unreadable after upscale | Pixel font too small or too thin at low res | Enlarge headline, thicken strokes, test at full 1080x1920 |
| Render queue stalls | Both vox-render slots busy | Wait politely — never pkill render processes, never bypass the queue |
| Loop visibly jumps | Background layer not tileable | Make each background layer a tile exactly as wide as its repeat distance and wrap the offset with modulo |

## What it will not do

It will not produce photorealistic or 3D-rendered footage — that
would break the no-AI-label rule. If a shot starts looking
photoreal, rebuild it in code, do not patch it with a generated
frame. It will not rebuild Days 2–10 on its own — Day 1 only,
until Syed picks the style after watching it. It will not invent
facts, counters, or dates — every number on screen must come from
the narration / sourced facts for that day. It will not re-record
narration — reuse the existing mix.

---

# Style 11 — Iffy Atlas (map-stage explainer)

Explain a disaster the way Iffy Atlas explains a map story: the
map IS the stage, tiny flat characters act on it, one simple
diagram carries the whole argument, and huge captions do the
talking. No presenter, no plain studio background, no tables.

Reference: YouTube Short "Trump Asked Texas for 5 Seats. He Got
-1.", Iffy Atlas (@iffyatlas, 5.93K subscribers, 58 videos),
~58 s, https://youtube.com/shorts/nj2bmMU2f50 — tagline "Maps,
empires and what-ifs, told tiny." This skill is a code-built
adaptation of that style for the Vox Disaster Series; it is not
affiliated with Iffy Atlas.

**Provenance:** Nov 30, 2026 — style watched in full and story
written; **Day 1 test DONE Nov 30** (32.4 s, 1080x1920 H.264 +
AAC, 9/9 shots verified from the final MP4). Syed sent the Short
on Nov 30 and said to keep this style for testing. **Nov 30
correction:** Syed flagged the Day 1 test's DROP shot as awful —
the figure still reads as a table; the DROP fix is pending and
must follow the Figure Rules above before this style is shown as
finished. This is a Day 1 test only. Days 2–10 do NOT rebuild in
this style unless Syed picks it after watching Day 1.

## The stage: a map, full-bleed

- **Almost every shot is a full-bleed map**, with flat cartoon
  figures, diagrams, and huge captions pasted on top. The map
  never becomes a small inset or a background blur — it is the
  scene.
- The camera lives on the map: continuous slow zooms and pans
  across it (Ken Burns) between beats.

## Palette

- **Terrain base:** mottled rust-brown, tan, olive-green land;
  teal / dark-blue water.
- **Flat colours on top:** bright red, bright blue, sunshine
  yellow, cream, black outlines, gold accents.
- No hex values are fixed by the source material — none is given
  here because none was specified. Pick one fixed palette per
  build and record the exact hex values in that build's `NOTES.md`
  so later shots and days stay consistent.

## Characters: chibi tokens

- **Flat, heavy-outlined chibi tokens as actors.**
  Super-deformed figures — oversized square heads, tiny bodies,
  dot eyes.
- Characters are **recognisable by code, not detail**: colour,
  hair, outfit, one prop. Do not add facial detail, shading, or
  realistic proportions — that breaks the style.
- The Day 1 character is the same red-cap chibi token throughout
  — oversized square head, red cap, navy top, red stripe — used as
  a countable token, not a portrait.
- DROP / COVER / HOLD ON per the Figure Rules above — in chibi
  form: big square head, red cap, face, hand, and feet all visible
  on the map floor. **No competing diagram in frame during the
  figure shots** — clear the frame for shots 4–6: figure only,
  one caption, no diagram.

## The one repeated diagram

- **ONE simple diagram, repeated, stands in for a whole argument.**
  In the Texas Short it is five seesaws (grey fulcrum, orange
  plank, 2 red vs 2 blue figures) showing "spread voters thin,
  every seat was close". A colour flip shows the result.
- For Day 1 the repeated diagram is a **shake meter /
  building-tilt diagram** (a building on a tilting base with a
  needle) that stands in for "how strong was it".
- Rule: invent the diagram once per day, then reuse it — do not
  introduce a second competing diagram mid-video. The repetition
  is what makes the argument land.

## Text: kinetic captions and ribbon labels

- **Huge kinetic captions, bottom centre:** heavy bold sans, key
  word in **sunshine yellow**, rest in **white**, thick black
  outline / drop shadow, appearing **word by word** with the
  narration.
- **Numbers never arrive as a table.** They arrive as placards,
  pills, or caption words: "+5" green, "-1" red, "32 YEARS" white
  pill. A number in a table or a chart grid is a defect — rework
  it into a placard or a caption word.
- **Ribbon labels:** cream ribbons with black serif type for place
  names ("HOUSTON", "AUSTIN", "ILLINOIS" in the reference; "NEW
  YORK" for Day 1). Map labels in white bold sans with black
  outline.
- Text is short headlines only — never paragraphs, never a wall of
  caption text.

## Copyability caveat — read this before building

- **The photographic satellite terrain texture CANNOT be copied
  with code alone.** The reference's mottled brown/olive land and
  textured teal water are photographic. Do not try to fake the
  photo texture, and do not drop in a satellite image or an
  AI-generated terrain — either would break the code-built,
  no-AI-label rule.
- **Replace it deliberately with a flat stylised terrain drawn in
  code** — same rust / tan / olive / teal palette, flat shapes, no
  photo base. That keeps the video code-built and publishable
  WITHOUT an AI label. Say so in the build's `NOTES.md`: "flat
  stylised terrain, deliberate replacement for the photographic
  satellite base."
- The original's soft textured shading looks raster-rendered; ours
  stays flat vector throughout. Do not use AI/raster-rendered
  figures.

## Motion rules

- **Pacing: a new beat every 2–4 seconds.** Nothing stays static.
  If a shot sits still for 4 seconds, add a zoom, a pan, a pop, or
  a caption beat.
- **Continuous slow zooms/pans** across the map (Ken Burns).
- **Hard cuts** between map, interior, and diagram. No dissolves,
  no crossfades.
- **Small pops/bobs** for characters — a token pops in, bobs once,
  settles. Keep pops small; the map is the star, not the bounce.
- Animated hand-drawn outlines (SVG path) are in-style for
  diagrams and labels.
- No UI controls. No shake — ever.

## Build pipeline

Single self-contained HTML file, rendered to MP4. No audio files
are included in this skill; narration is reused from the existing
mix.

1. **Write the source HTML** — one self-contained file (inline CSS
   + JS, no external libraries or images), 9:16 vertical
   1080x1920, scaled to fit the viewport and centred. Draw the
   flat stylised map and all tokens/diagrams in SVG/canvas.
   Implement `window.seek(t)` so the renderer can jump to any
   time.
2. **Render with vox-render.mjs** — the shared renderer (see
   Shared base spec). Cooperative 2-slot queue: at most 2 renders
   run at once; if both slots are busy it waits politely. **Never
   pkill render processes** and never run a second render around
   the queue.
   ```bash
   node ~/workspace/custom-skills/mma-animation/scripts/vox-render.mjs index-iffyatlas.html --out day1-iffyatlas-vertical-silent.mp4 --w 1080 --h 1920 --fps 24 --dur 32.4
   ```
3. **Add the narration mix** (ffmpeg, mux the existing `mix.wav` —
   do NOT re-record) to produce the final MP4 with audio.
4. **Extract one mid-shot frame per shot** from the final MP4 into
   `frames-final/` for the eye-check.
5. **Verify** (see Verification checklist) before calling anything
   done.

Output layout per build (relative paths inside the build folder):

```
day-01-nyc-earthquake-iffyatlas/
  index-iffyatlas.html           source
  day1-iffyatlas-vertical.mp4    final (H.264 + AAC)
  day1-iffyatlas-vertical-silent.mp4
  NOTES.md                       palette hex, terrain note, decisions, fixes
  frames-final/                  one mid-shot frame per shot
  render log
```

## Worked Day 1 example — NYC Earthquake, ~32.4 s, 9 shots

Reuse the existing Day 1 narration mix (Helio avocado_v2:MAI_03,
32.4 s, from `day-01-nyc-earthquake-explainer/mix.wav`). Do NOT
re-record. Same facts, same 9-shot structure as the Flat Vector
Explainer rebuild.

Stage: a flat stylised map of the US East Coast / NYC area as the
full-bleed background throughout, zooming and panning between
beats. Character: the same red-cap chibi token throughout. One
repeated diagram: the shake meter / building-tilt diagram.

| # | Shot | Time | What happens (Iffy Atlas) | Caption / label |
|---|---|---|---|---|
| 1 | Question | 0–3.5 s | Title card: flat stylised NYC map, rust/tan land, teal water, red chair/house icons, big chibi character holding a placard. Huge stacked kinetic caption, key word yellow. | A HUGE EARTHQUAKE JUST HIT NEW YORK |
| 2 | 2024 proof | 3.5–7 s | Zoom into New Jersey on the map; epicenter star pops in with a thick wobbly white outline, ripple rings spread Virginia to Maine. Counter placard ticks up. | APRIL 5 2024 / MAGNITUDE 4.8 / 180,000+ FELT IT |
| 3 | 2011 turn | 7–11 s | Map zoom to NYC streets; a line of chibi figures hurrying outside. Ribbon label "NEW YORK". | MILLIONS HURRIED OUTSIDE — THAT WAS THE DANGER |
| 4 | DROP | 11–15 s | **Figure shot.** Chibi character drops to hands and knees — big square head, red cap, face, hand and feet all visible on the map floor. No competing diagram in frame. | 1. DROP |
| 5 | COVER | 15–19 s | **Figure shot.** Whole table in frame (flat, heavy black outline), lamp on top, character readable underneath. Table is the hero. | 2. COVER |
| 6 | HOLD ON | 19–22 s | **Figure shot, hands only.** Two chibi hands gripping one real table leg, whole leg visible. | 3. HOLD ON |
| 7 | Aftershocks | 22–25 s | Repeated diagram: seismograph trace / tilt meter, ground waves ripple across the map, character stays covered. | EXPECT AFTERSHOCKS |
| 8 | Wires + stairs | 25–29 s | Map zoom to a street: pole with sagging wire and spark, character standing well back (30 FEET arc); then stairs with an EXIT sign, character walking down. | STAY 30 FEET BACK / USE THE STAIRS |
| 9 | Takeaway | 29–32.4 s | Colour flip: the map calms, safe zones turn blue/cream. Three-part card builds: DROP, COVER, HOLD ON. | DROP. COVER. HOLD ON. / NYC · DAY ONE |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Looks like a satellite photo | Photographic terrain base (or an AI terrain) used | Rebuild the terrain flat in code, same palette; record the deliberate replacement in NOTES.md |
| Numbers read as a chart | Data shown as a table/grid | Rework every number into a placard, pill, or caption word |
| Argument doesn't land | A new diagram per shot instead of one repeated diagram | Pick the day's one diagram (Day 1: shake meter / building tilt) and repeat it; use a colour flip for the result |
| Feels static / slide-like | No Ken Burns move, beats longer than 4 s | Add continuous slow zoom/pan; cut a new beat every 2–4 s; add small pops/bobs |
| Characters look realistic | Detail, shading, or realistic proportions added | Strip back to code-recognisable tokens: colour, hair, outfit, one prop; oversized square head, tiny body, dot eyes |
| Figure shots unreadable | Competing diagram or caption crowding the figure | Clear the frame for shots 4–6: figure only, one caption, no diagram |
| Render queue stalls | Both vox-render slots busy | Wait politely — never pkill render processes, never bypass the queue |

## What it will not do

It will not reproduce the reference's photographic satellite
terrain — that texture cannot be copied with code alone, and
faking it with a photo or AI frame would break the no-AI-label
rule. The flat stylised terrain is a deliberate replacement, not a
failed copy. It will not produce photorealistic or 3D-rendered
footage. If a shot starts looking photoreal, rebuild it in code,
do not patch it with a generated frame. It will not rebuild Days
2–10 on its own — Day 1 only, until Syed picks the style after
watching it. It will not invent facts, counters, or dates — every
number on screen must come from the narration / sourced facts for
that day. It will not re-record narration — reuse the existing mix.

---

# Shared worked Day 1 example — NYC Earthquake (all styles)

Same 9-shot script, facts and narration in every style; only the
visual style changes. Timings from the verified builds
(S1 0–4.8, S2 4.8–8.3, S3 8.3–11.3, S4 11.3–14.3, S5 14.3–17.7,
S6 17.7–20.5, S7 20.5–23.9, S8 23.9–30.4, S9 30.4–32.4):

| # | Shot | On screen (every style) |
|---|---|---|
| 1 | Question | "A HUGE EARTHQUAKE JUST HIT NEW YORK — BUILDINGS ARE DOWN. HOW DO YOU SURVIVE DAY ONE?" over a shaking skyline |
| 2 | The quake | "APRIL 5, 2024 / MAGNITUDE 4.8"; "180,000+ / Did you feel it? / REPORTS / FELT FROM VIRGINIA TO MAINE"; "NEW YORK DOES NOT HAVE AN EARLY WARNING SYSTEM". Source: U.S. Geological Survey |
| 3 | Last time | "AUGUST 23, 2011 / MAGNITUDE 5.8 · VIRGINIA"; "STRONG SHAKING STOPPED AFTER ABOUT 5 SECONDS"; "MILLIONS HURRIED OUTSIDE / WASHINGTON, D.C. · NEW YORK CITY · EASTERN CITIES"; "DANGER FROM FALLING BRICKS AND GLASS". Source: U.S. Geological Survey |
| 4 | 1. DROP | Real person on hands and knees (Figure Rules); "1. DROP / DROP DOWN ONTO YOUR HANDS AND KNEES" |
| 5 | 2. COVER | Whole sturdy table, person underneath; "2. COVER / COVER YOUR HEAD AND NECK UNDERNEATH A Sturdy Table" |
| 6 | 3. HOLD ON | Two hands gripping a table leg; "3. HOLD ON / HOLD ON TO YOUR SHELTER UNTIL THE SHAKING STOPS" |
| 7 | Aftershocks | "EXPECT AFTERSHOCKS / MAIN SHOCK / AFTERSHOCKS / M 4.8 / M 3.1 / M 2.6"; "IF SHAKING STARTS AGAIN — DROP, COVER, HOLD ON". Source: U.S. Geological Survey |
| 8 | After the shaking | Downed wire + stairs; "30 FEET / DANGER"; "CHECK FOR INJURIES / TREAT ALL WIRES AS live / STAIRS ONLY AFTER SHAKING STOPS — IF TOLD TO LEAVE / EXIT" |
| 9 | Takeaway | "DROP, COVER, HOLD ON." / "PART ONE" |

# Shared verification checklist (do this before showing any video)

1. Eye-check all 9 shots from the final MP4 (not from the HTML) —
   mid-shot frame captures, one per shot (Explainer reference
   times: ~2.4, 6.8, 9.8, 12.8, 16.0, 19.1, 22.2, 28.5, 31.4 s).
2. Every date, name and number matches the fact list, character
   for character.
3. **Figure check — the one that matters most:** DROP reads as a
   person at thumbnail size (Figure Rules, not a checklist);
   COVER shows the whole table with a readable person underneath
   (never a blob); HOLD ON is just two fingered hands on one real
   leg. If any figure reads as furniture or a tank at a glance,
   the build fails — redraw it.
4. Opening headline slot pop-in fires; end card resolves fully.
5. No card covers another card's text; no cut-off text; no
   misspelt names.
6. Motion is continuous in every shot — sample pixel change
   between frames 0.5 s apart; never 0% in any window. Apply the
   style's own motion target (Explainer 6.0–14.5% per 0.5 s;
   Code 9.7–58.9%; Vox v3 ~2.4% per 0.08 s; Paper Cutout no
   window at 0%).
7. `ffprobe` the final file: 1080x1920, H.264 video + AAC audio,
   ~32.4 s, 778 frames at 24 fps, audio present.
8. Confirm the frame is full-height — no dead band top or bottom.
9. Confirm no AI stills anywhere in the file (Watercolor: record
   the label decision first — see its section). Grep the HTML for
   embedded images where the style allows none.
10. Style-specific checks: Watercolor — S5 tabletop fully in
    frame, no baked-in text in stills; Paper Cutout — fluting on
    every backdrop, zero frozen intervals; Paint Doodle — no
    halftone/grain/vignette, no navy backgrounds; Textured
    Stickman — the sheet figure in every shot, tone serious;
    Pixel Art — pixels crisp squares, sprite ≥40% of frame
    height, no gags on shots 4–6; Iffy Atlas — map full-bleed,
    flat stylised terrain, numbers only as placards/pills, one
    repeated diagram; ZackD — clay look holds, no outlines on
    figures, nothing photoreal.

# What this skill will not do

- Invent a fact, a date, a quote, or a place name.
- Recreate a real brand's logo from memory. Use plain type set in
  the brand's name, or the user's own files.
- Claim a trend is caused by one thing. Say "one reason", not
  "the reason".
- Use any AI-generated image, video frame or still — that would
  break the no-AI-label standing rule (Watercolor Story is the
  one flagged exception: its stills are generated and its label
  question is unresolved — see its section).
- Ship a silent video as finished — narration audio is muxed in
  after the render; a silent MP4 is an intermediate, not the
  deliverable.
- Build Days 2–10 in a style Syed has not picked after watching
  Day 1 (Day-1-first rule).
- Rebuild Days 2–10 in ZackD Films — Syed rejected it for the Vox
  series.
- Mix styles: each style's palette, motion rules and references
  stay in its own section. Do not blend Explainer's glow into
  Story, Code's constant motion into Story, or any style's
  identity markers (Kurzgesagt birds, Iffy Atlas photo terrain,
  ZackD photoreal drift) into another style.

# Source index

This skill merges, verbatim in substance, the 11 single-style
skills (all v1.0.0, MIT, Nebula Audio USA, Nov 28–30, 2026):

| Style in this file | Source skill |
|---|---|
| 1 Flat Vector Explainer | `flat-vector-explainer` |
| 2 Flat Vector Code | `flat-vector-code` |
| 3 Watercolor Story | `watercolor-story-animation` |
| 4 Flat Vector Story | `flat-vector-story` |
| 5 Vox v3 | `vox-v3` |
| 6 Paper Cutout | `paper-cutout-animation` |
| 7 Paint Doodle | `paint-doodle-animation` |
| 8 Textured Stickman | `textured-stickman` |
| 9 ZackD Films | `zackd-films` |
| 10 Pixel Art | `pixel-art-animation` |
| 11 Iffy Atlas | `iffy-atlas-map-explainer` |

Updates applied in this merge (Nov 30, 2026): Iffy Atlas Day 1
test now DONE (was "build NOT started"); ZackD rejection and
Pixel Art pick recorded; the Figure Rules rewritten from Syed's
Nov 30 corrections (silhouette test, not checklist) and the
Explainer redraw order noted; Watercolor's S5 COVER break and
label flag carried over unchanged.
