# Contributing to Motion Skill

This repo is a library of motion-graphics technique records packaged as agent skills. Each skill is plain Markdown: a short `SKILL.md` operating guide plus a `references/` folder holding the long-form source record. There is no build step and no runtime dependency — contributions are mostly careful writing, and sometimes careful measurement.

## Ways to contribute

- **Fix a skill's `SKILL.md`** — a step that is ambiguous, a missing edge case, a coupling between values that isn't stated.
- **Add or correct a reference file** (`references/*.md`) — a fuller technique record, a corrected frame table, a case study that was actually measured.
- **Add a new skill** — a technique that doesn't fit the existing four. Open an issue first; a new skill has to earn its place.
- **Report a wrong number** — a frame count, an fps, a duration, a type scale, an easing value that doesn't match the piece.
- **Improve the docs** — `README.md`, the tree listing, this file.

## Before you open a pull request

1. **Open an issue first** for anything beyond a typo, so the change can be discussed before the work is done.
2. **Keep the structure intact.** Each skill folder needs a `SKILL.md` with valid frontmatter (`name`, `description` at minimum) and its `references/` folder. Skills reference each other and their own references by relative path — if you rename or move a folder, update every file that links to it, starting with the table in `README.md`.
3. **Frontmatter descriptions are the trigger.** The `description` in `SKILL.md` is what an agent reads to decide whether to load the skill. Changing it changes when the skill fires, so keep it accurate about what the skill covers and when to use it.

## The two rules that matter most

- **A technique is only documented here if it actually rendered.** Every value in these files came from a piece that was built and then checked on decoded frames. If you add a technique, include the values that shipped and say which ones were set by eye.
- **Study method, never copy output.** Do not submit assets, logos, wordmarks, prompts or copy that reproduce another brand's identity. Reference brands can be named as the idiom being studied; their visual identity is not redistributable.

## How to measure before you write

Numbers in this repo are measurements, not impressions. The `motion-reference-teardown` skill documents the workflow; in short:

```bash
ffprobe -v error -show_entries format=duration:stream=width,height,r_frame_rate \
        -of default=nw=1 clip.mp4
ffmpeg -i clip.mp4 -vf "fps=1,scale=480:-1,tile=6x5" -frames:v 1 sheet.png
```

Then:

- **State the fps per document.** Frame numbers are 1-based unless the file says otherwise; time in seconds is `frame / fps`. Say when a teardown decoded with `-start_number 0`.
- **Label approximations as approximate.** A value set by eye is "approximate"; a value read off a decoded frame is measured.
- **State uncertainty instead of hiding it.** Where a beat boundary is accurate only to a few frames, or a mono mix cannot prove an attribution, write that down. A confident wrong number is worse than a stated range.
- **Express type and layout as a share of frame height**, not pixels, so the spec survives a different canvas.

## Style for `SKILL.md` and reference files

- Write rules an agent can execute, not advice it can interpret. "Hold the camera on the character until the turn completes" beats "keep it smooth".
- Where a rule exists because of an observed failure — a value that broke the seam, a morph that read as a pop — say so briefly, so the rule doesn't get softened away later.
- Keep frontmatter (`name`, `description`) in the same format as the existing skills.
- In `SKILL.md`, keep the operating guide short and move the long record to `references/`. Nothing has been trimmed from this repo to make skills shorter; the split is intent, not compression.
- Say which values are coupled. A reader should be able to change one number without silently breaking the piece.

## Review

A PR is ready when a reader with the reference file can rebuild the piece and land on the same frames. Reviewers will check the numbers against the source, not the prose against taste.

## Code of Conduct

Participation in this project is governed by `CODE_OF_CONDUCT.md`.
