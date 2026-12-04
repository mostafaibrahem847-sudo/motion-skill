# Motion Skill

A working library of motion-graphics technique records, packaged as agent skills: frame-accurate breakdowns of real videos and complete build guides you can hand straight to a human editor or an AI coding agent.

Every number in these documents came from a piece that was actually rendered and then checked on decoded frames. They are not mood boards or theory — they are instructions you can execute.

---

## What is in here

| Skill | What it covers |
| --- | --- |
| [`skills/calm-motion-world/`](skills/calm-motion-world/) | Calm motion in one continuous world: a single character travels between scenes, the camera follows, a path trace links them, cut-out corner elements, huge type, Arabic kashida stretching, one signature sound per event. Includes the original English guide, the Arabic edition, and an approved 60 s vertical Arabic explainer as a worked example. |
| [`skills/card-montage-shape-morph/`](skills/card-montage-shape-morph/) | 10–15 s square brand montage: baseline-rise type, card constellation, two-body collision, signed-distance-field word merge, superellipse capsule → circle, isotropic contraction to a dot, dot → UI card, counters and rings, one perspective tilt, pixel-mosaic logo. The full 24-technique record is in `references/`. |
| [`skills/saas-motion-promo/`](skills/saas-motion-promo/) | Continuous 1:1 SaaS/platform promo in 8 scenes: type-on, composer, card ring, dot map, notification feed, assistant chat, live room, logo gather — with a named easing vocabulary, per-scene parameters, a VO + SFX + music chain, seam verification and a pre-send checklist. |
| [`skills/motion-reference-teardown/`](skills/motion-reference-teardown/) | Turn a reference video into a measured build spec: ffprobe/ffmpeg measurement, contact sheets, frame-diff motion series, beat tables, type scale as % of frame height, palette sampling, audio evidence limits, and a keep/drop → beat sheet conversion. Two full case studies included. |

Each skill is a directory with a `SKILL.md` (loaded on demand) and a `references/` folder holding the long-form originals. Nothing was thrown away to make the skills shorter — the condensed file is the operating guide, the reference is the source record.

---

## Quick start

There is no build step, no install, and no runtime. Clone the repo and read.

```bash
git clone https://github.com/mostafaibrahem847-sudo/motion-skill.git
cd motion-skill
```

Then open the skill that matches the piece you are making:

- A calm vertical story with a character → `skills/calm-motion-world/SKILL.md`
- A brand spot with shape morphs and cards → `skills/card-montage-shape-morph/SKILL.md`
- A platform or SaaS product promo → `skills/saas-motion-promo/SKILL.md`
- Studying a reference video before making your own → `skills/motion-reference-teardown/SKILL.md`

All values are starting points. The guides say which numbers are coupled, so you can change one without breaking the piece.

---

## Install as skills (optional)

The `skills/` directory is already in the portable [Agent Skills](https://agentskills.io/specification) layout. To make the skills available globally to Pi, Claude Code or any compatible agent, copy or link the four directories into your user skills folder:

```bash
cp -r skills/calm-motion-world \
      skills/card-montage-shape-morph \
      skills/saas-motion-promo \
      skills/motion-reference-teardown \
      ~/.agents/skills/
```

Pi scans `~/.agents/skills/` automatically. Use `/reload` after adding them to an active session. On Windows, junctions work the same way:

```bat
mklink /J "%USERPROFILE%\.agents\skills\calm-motion-world" "%CD%\skills\calm-motion-world"
```

---

## Using these with an AI agent

Every guide is written to be pasted into an agent session (Claude Code, Codex, Pi, or any Markdown-reading agent). The recommended loop:

1. Hand over the `SKILL.md` plus a short brief: the idea, the length, the frame shape (vertical / square / wide), and the mood.
2. Say what to keep and what to drop.
3. Supply what the agent cannot invent: your colours, fonts, copy, and voice recording.
4. Ask for **one still frame per beat** and approve the stills before any full render. A wrong layout is cheap in a still and expensive after a render.
5. Render, then run the doc's own checklist on the encoded file.

For reference work, start with `motion-reference-teardown`; it produces the measurement tables and the beat sheet the other three build from.

---

## Repository layout

```
motion-skill/
├── skills/
│   ├── calm-motion-world/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── calm-motion-world-en-original.md
│   │       ├── calm-motion-world-ar.md
│   │       └── approved-60s-build.md
│   ├── card-montage-shape-morph/
│   │   ├── SKILL.md
│   │   └── references/samsung-techniques-full.md
│   ├── saas-motion-promo/
│   │   ├── SKILL.md
│   │   └── references/full-build-guide.md
│   └── motion-reference-teardown/
│       ├── SKILL.md
│       └── references/
│           ├── case-calm-37s-arabic.md
│           └── case-glossy-22s-gulf.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
└── README.md
```

---

## Conventions used in the docs

- **Frame numbers are 1-based unless a document says otherwise.** Time in seconds is `frame / fps`. Check the stated fps per document (60 fps for the montage, 30 fps for the explainers and teardowns). Teardown files that decode with `-start_number 0` say so.
- **Approximate values are labelled approximate.** Measured values were verified on decoded frames from the encoded file.
- **`$` prices, Arabic copy and palette hexes are reproduced as they appear** on screen in the reference, for study — not for reuse.
- **Uncertainty is stated, not hidden.** Where a beat boundary is only accurate to a few frames, the doc says so. Where a mono mix cannot prove an audio attribution, it says that too.

---

## Contributing

Corrections, clearer steps, and additional technique records are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, and open an issue before anything beyond a typo fix.

Two rules that matter most:

- **A technique only gets documented here if it actually rendered.** Include the values that shipped and note anything set by eye.
- **Study method, never copy output.** Do not submit assets, logos, or prompts that reproduce another brand's identity.

---

## License

MIT — see [LICENSE](LICENSE).
