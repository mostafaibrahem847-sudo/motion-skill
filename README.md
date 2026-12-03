# Motion Skill

A working library of motion-graphics technique records: frame-accurate breakdowns of real videos and complete build guides you can hand straight to a human editor or an AI coding agent.

Every number in these documents came from a piece that was actually rendered and then checked on decoded frames. They are not mood boards or theory — they are instructions you can execute.

---

## What is in here

| File | Language | What it covers |
| --- | --- | --- |
| [`skills/samsung-techniques-v2.md`](skills/samsung-techniques-v2.md) | EN | Complete 12.6 s square brand montage: 8 beats, 24 named techniques (word merge via signed-distance fields, dot→card morph, card constellation, pixel-mosaic logo build, tonal sound design) plus a full parameter sheet. |
| [`skills/techniques-en-v2.md`](skills/techniques-en-v2.md) | EN | Calm vertical motion in one continuous world: a travelling character, a camera that follows, a path trace linking scenes, kashida stretching for Arabic type, one signature sound per event. |
| [`skills/techniques-ar-v2.md`](skills/techniques-ar-v2.md) | AR | The same calm-world guide written in Arabic, including the agent hand-off steps. |
| [`skills/reference_analysis.md`](skills/reference_analysis.md) | EN | Beat-by-beat teardown of a 37.6 s vertical piece: the plug-character cursor and its cable, circle-wipe transitions, whip zoom, measured typography, palette, and how to map it to a 30 s cut. |
| [`skills/reference2_analysis.md`](skills/reference2_analysis.md) | EN | Beat-by-beat teardown of a 22.5 s Gulf-Arabic promo: glossy 3D objects as visual words, orbit-ring background, type scale, price-beat construction, and what makes it read as premium. |

Each technique doc follows the same shape: what it builds, the beats, the exact values, the reason the technique works, and a checklist that catches a bad frame before you render.

---

## Quick start

There is no build step, no install, and no runtime. Clone the repo and read.

```bash
git clone https://github.com/mostafaibrahem847-sudo/motion-skill.git
cd motion-skill
```

Then open the file that matches the piece you are making:

- Building a **brand spot with shape morphs** → `skills/samsung-techniques-v2.md`
- Building a **calm vertical story with a character** → `skills/techniques-en-v2.md` (or `-ar` for Arabic)
- **Studying a reference video** before shooting your own → `skills/reference_analysis.md`, `skills/reference2_analysis.md`

All values are starting points. The guides tell you which numbers are coupled, so you can change one without breaking the piece.

---

## Using these with an AI agent

Every guide is written to be pasted into an agent session (Claude Code, Codex, or any Markdown-reading agent). The recommended loop:

1. Hand over the file plus a short brief: the idea, the length, the frame shape (vertical / square / wide), and the mood.
2. Say what to keep and what to drop.
3. Supply what the agent cannot invent: your colours, fonts, copy, and voice recording.
4. Ask for **one still frame per beat** and approve the stills before any full render. A wrong layout is cheap in a still and expensive after a render.
5. Render, then run the doc's own checklist on the encoded file.

---

## Repository layout

```
motion-skill/
├── skills/
│   ├── samsung-techniques-v2.md    # 12.6 s montage, 24 techniques, parameter sheet
│   ├── techniques-en-v2.md         # calm one-world motion (English)
│   ├── techniques-ar-v2.md         # calm one-world motion (Arabic)
│   ├── reference_analysis.md       # teardown: 37.6 s vertical piece
│   └── reference2_analysis.md      # teardown: 22.5 s Arabic promo
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
└── README.md
```

---

## Conventions used in the docs

- **Frame numbers are 1-based.** Time in seconds is `frame / fps`. Check the stated fps per document (60 fps for the montage, 30 fps for both teardowns).
- **Approximate values are labelled approximate.** Measured values were verified on decoded frames from the encoded file.
- **`$` prices, Arabic copy and palette hexes are reproduced as they appear** on screen in the reference, for study — not for reuse.
- **Uncertainty is stated, not hidden.** Where a beat boundary is only accurate to a few frames, the doc says so.

---

## Contributing

Corrections, clearer steps, and additional technique records are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, and open an issue before anything beyond a typo fix.

Two rules that matter most:

- **A technique only gets documented here if it actually rendered.** Include the values that shipped and note anything set by eye.
- **Study method, never copy output.** Do not submit assets, logos, or prompts that reproduce another brand's identity.

---

## License

MIT — see [LICENSE](LICENSE).
