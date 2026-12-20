# One Little AI Story — Daily Workflow

Jie's daily Instagram series on **@the_1_percent.ai**: one small, true story
per day about building Winkpost with AI, no code background.

## The pipeline (Jie only taps "post")

1. **Codex — every day 18:00 ET**: writes the next episode (5 carousel
   slides + caption draft) and commits it here under
   `episodes/YYYY-MM-DD-epXX/`.
2. **Chubby (assistant)**: pulls this folder, reshapes the caption —
   short, human, story-first — fixes hashtags, checks every slide visually,
   then shows Jie the final package with one tap: **post**.
3. **Jie**: taps post. Nothing else. No relaying, no translating.

## Why this exists (EP.01 lesson, 2026-12-19)

EP.01 "The 10-Second Freeze" shipped with beautiful slides but a caption
Jie himself didn't want to read: too technical, front-desk/kitchen analogy
explained at length, bug mechanics nobody outside dev cares about.
The line that worked was the human one:

> AI didn't just help me build an app. It opened a door to a life I never
> imagined for myself.

Rule from now on: **story first, feeling first, technique in one line max.**

## Files

- `CODEX-PROMPT.md` — paste this to Codex once to set up its daily job.
- `CAPTION-RULES.md` — how Chubby reshapes every caption before posting.
- `episodes/` — one folder per episode: `slides/` (5 images, posting
  order), `caption-draft.md` (Codex), `caption-final.md` (Chubby, posted).
