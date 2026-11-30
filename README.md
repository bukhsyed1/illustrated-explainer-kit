# Illustrated Explainer Kit

**Version 1.0.0** — All 11 Vox Disaster Series animation styles in one skill.

Build a Vox Disaster Series episode (about 30 seconds, vertical
1080x1920) in any of the 11 tested animation styles — Vox v3, Paper
Cutout, Paint Doodle, Flat Vector Explainer, Watercolor Story,
Textured Stickman, Flat Vector Story, Flat Vector Code, ZackD Films,
Pixel Art, or Iffy Atlas — from one shared code-drawn base spec.
Every frame is code — publishable WITHOUT an AI label (Watercolor
Story is the one flagged exception: its stills are AI-generated and
its label question is unresolved — see SKILL.md).

## The 11 styles

| # | Style | Arena rank | Status Nov 30, 2026 |
|---|---|---|---|
| 1 | Flat Vector Explainer | 1 (winner, 59–54) | Series house style; 10-day rebuild done; full redraw ordered Nov 30 |
| 2 | Flat Vector Code | 2 | Closest runner-up; use when a brief needs maximum motion |
| 3 | Watercolor Story | 3 | Stills are AI-generated — label question UNRESOLVED |
| 4 | Flat Vector Story | 4 | Quiet diagram-led style; Day 2 Aftershocks building Nov 30 |
| 5 | Vox v3 | 5 | Richer code-drawn Vox; smooth sine calm motion |
| 6 | Paper Cutout | 6 | Warm paper diorama; known freeze weakness |
| 7 | Paint Doodle | 7 | Hand-drawn rough.js doodles; never freezes |
| 8 | Textured Stickman | 8 | Small stick figure, serious tone |
| 9 | ZackD Films | — | REJECTED by Syed Nov 30 — OUT for the Vox series |
| 10 | Pixel Art | — | Day 1 test DONE Nov 30, 9/9 verified |
| 11 | Iffy Atlas | — | Day 1 test DONE Nov 30; DROP fix pending |

## What it does

Given a script (one line per shot, 9 shots for ~32 s) and a fact
list with sources, it tells the agent how to pick a style with the
picker guide, build one self-contained HTML file in that style, and
render it to MP4:

1. Pick the style — default is Flat Vector Explainer, the Arena
   winner and the style Syed called the best-looking of the eleven.
2. Build Day 1 first, verify it by eye from the final MP4, and
   only then build Days 2–10 in that style.
3. Render with `vox-render.mjs` (2-slot queue, 24 fps, 778 frames)
   and mux in the existing narration audio — never re-record.

The skill's hard rules are the Figure Rules (Syed's Nov 30
corrections): a person must read as a human at a glance from the
silhouette, not from a checklist. DROP is a three-quarter view with
an arched back, head below shoulders, distinct bent limbs — never a
straight horizontal body on straight pillars. COVER keeps the whole
table as the hero with a readable person underneath — never a single
dark blob. HOLD ON is just two fingered hands on one real table leg.

## Install

Works in Claude Code, Antigravity / Gemini CLI, Muse, or any agent
that loads skills from a folder (SKILL.md format).

```bash
# Copy the skill into your skills folder, e.g. Claude Code:
cp -r illustrated-explainer-kit ~/.claude/skills/
# Antigravity / Gemini CLI: copy to your skills directory and restart the agent.
```

## How to use it

1. Start from an episode brief: the disaster, the day, the 9-shot
   script, the sourced facts (Ready.gov / CDC for survival
   guidance), and the narration audio.
2. Choose the style using the picker guide in SKILL.md, then follow
   that style's section — palette, figures, text, motion, pipeline
   quirks, failure modes.
3. Build one self-contained HTML file (1080x1920) with code-drawn
   inline SVG scenes, kinetic headlines as real text, and a
   `window.seek(t)` function driving all animation.
4. Render it to MP4 with the shared renderer:

```bash
node ~/workspace/custom-skills/mma-animation/scripts/vox-render.mjs index.html \
  --out day1-vertical.mp4 --w 1080 --h 1920 --fps 24 --dur 32.4
```

5. Verify from the final MP4: eye-check all 9 shots, `ffprobe`
   1080x1920 H.264 + AAC, DROP reads as a real person at thumbnail
   size, COVER shows the whole table, HOLD ON shows two fingered
   hands on a real table leg, opening pop-in fires, full-height
   frame. See SKILL.md — Shared verification checklist.

## Source

This skill merges the 11 single-style skills (all v1.0.0, MIT,
Nebula Audio USA, Nov 28–30, 2026): `vox-v3`,
`paper-cutout-animation`, `paint-doodle-animation`,
`flat-vector-explainer`, `watercolor-story-animation`,
`textured-stickman`, `flat-vector-story`, `flat-vector-code`,
`zackd-films`, `pixel-art-animation`,
`iffy-atlas-map-explainer`. Each style section keeps its source
skill's distinctive details — hex codes, motion numbers, pipeline
steps and failure modes — so a build in any one style can be done
from this file alone. See the Source index at the end of SKILL.md.

## License

MIT — see LICENSE.
