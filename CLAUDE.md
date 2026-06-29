# CLAUDE.md

This file gives guidance to Claude Code (and other AI assistants) when working in this repository.

## What this repository is

This is **not a software project**. It is a personal **health and supplement documentation** repository. It contains long-form Markdown notes that track a supplement regimen and its expected day-by-day effects on the body.

There is no application code, build system, package manager, test suite, or CI here. The "product" is the written content itself. Treat this repo like a documentation/notes repo, not a codebase.

## Repository structure

```
.
├── CLAUDE.md                        # This file
└── SUPPLEMENT_EFFECTS_TIMELINE.md   # Day-by-day (2-week) supplement effects writeup
```

### `SUPPLEMENT_EFFECTS_TIMELINE.md`

The main content file. It documents an 8-supplement daily stack (Creatine, Full Spectrum Minerals, Vitamin D, B Complex, CoQ10, Vitamin C, Vitamin K2, Vitamin E) and walks through what happens in the body across a 2-week period. Its structure, which should be preserved when editing:

- **Supplement Regimen** — the stack and dosages.
- **Phase sections** — grouped by day range (Days 1-2, 3-4, 5-7, 8-10, 11-14), each with: "What's Happening Inside Your Body", "What You Might Feel", and "Biochemical Events".
- **Day-by-Day Quick Reference** — a table tracking Energy / Strength / Mood / Focus / Sleep / Skin with an arrow/emoji legend.
- **Mechanism breakdown** — per-supplement: days-to-effect, mechanism, what you'll notice, peak effect.
- **Important Notes / Beyond 2 Weeks / Signs sections** — hydration, timing, sleep, expectations, and "doing it right vs. something's wrong" checklists.

## Conventions to follow

- **Format:** GitHub-flavored Markdown. Keep the existing heading hierarchy (`#`, `##`, `###`) and the section ordering.
- **Visual style:** The doc uses emoji as visual markers — phase headers use 🔴/🟡/🟢 to signal progression, ✅/❌ for positive/cautionary bullets, and the reference table uses directional arrows (➡️ ↗️ ⬆️). Match this style for consistency when adding content.
- **Tone:** Informative and encouraging, but grounded. The doc already includes realistic-expectations and "consult a healthcare provider" caveats — preserve those when editing.
- **Tables:** Keep the quick-reference table columns aligned with the legend defined directly beneath it.
- **Numbers/claims:** Dosages, day-to-effect ranges, and saturation percentages are specific. Do not silently change them; if asked to update a claim, change it deliberately and keep related sections (phase events + mechanism breakdown) in sync.

## Important: health content disclaimer

This content describes supplements and physiological effects but is **not medical advice**. When editing or extending it:

- Do not present claims as guaranteed medical outcomes; keep the existing hedging language ("might feel", "possible", "individual variation").
- Preserve the safety guidance (hydration, take-with-food, consult-a-doctor warnings).
- Do not add dosing recommendations beyond what the user explicitly requests.

## Git workflow

- Active development branch for AI-assisted changes: `claude/claude-md-docs-utzkl1`.
- A related branch `claude/supplement-consistency-tracking-CJrhY` also exists.
- Commit with clear, descriptive messages. Push with `git push -u origin <branch-name>`.
- Do **not** open a pull request unless explicitly asked.

## Working in this repo

- Since there is nothing to build, run, or test, "verifying a change" means **proofreading the rendered Markdown** for structure, consistency between related sections, and correct table/legend alignment.
- When asked to add a new supplement or phase, update every place it appears: the regimen list, the relevant phase sections, the quick-reference table, and the per-supplement mechanism breakdown.
