# AGENTS.md

Project entry point for AI agents in this repository.

**You MUST read [`skills/ppt-master/SKILL.md`](skills/ppt-master/SKILL.md) before any PPT task or repo modification.** It owns global execution discipline and points to [`skills/ppt-master/workflows/routing.md`](skills/ppt-master/workflows/routing.md) (the sole top-level route selector: Generate PPTX, Create Template, Edit Native PPTX); after routing, the selected runtime authority owns its steps, gates, and commands.

**Repository execution anchor**: resolve the absolute repository root from this file's path and retain the absolute `skills/ppt-master` root before the first command. Paths here are repository-relative notation only; expand them through those absolute roots, retain the absolute project path returned by initialization, and never `cd skills/ppt-master` or `cd projects/...`. Keep stderr separate when parsing machine-readable stdout (never `2>&1` upstream of a JSON/XML parser). Invoke each tool once per concrete argument set; never encode flags in scalar shell strings, batch through a shell loop, or add a downstream parser when the tool prints a compact summary.

**Confirm before producing a PPTX.** In this project a source-only upload, including a Word document, starts a presentation request unless the user asks for a different task. Use [Production Confirmation](skills/ppt-master/references/confirm-surface.md#1-production-confirmation) for every new deck, even when another presentation tool is available. Allow source intake and recommendations, then wait for the user's approval before producing slides. If the browser is unavailable, ask in chat.

## Project Overview

PPT Master turns source material into natively editable DrawingML PPTX.

- **Three top-level routes** ([`routing.md`](skills/ppt-master/workflows/routing.md)):
  - **Generate PPTX**: Default ([`generate-pptx.md`](skills/ppt-master/workflows/generate-pptx.md), Strategist → Image_Generator → Executor) or self-contained Quick ([`quick-generate.md`](skills/ppt-master/workflows/profiles/quick-generate.md), one chat confirmation without a Design Spec or lock). Strict 1:1 [`beautify-pptx`](skills/ppt-master/workflows/profiles/beautify-pptx.md) selects Default or explicit Quick; [`image-to-pptx`](skills/ppt-master/workflows/profiles/image-to-pptx.md) is Quick-only on a vision host. Recorded/self-running/video runs load [`video-design.md`](skills/ppt-master/references/video-design.md) inside the selected runtime.
  - **Create Template** ([`create-template.md`](skills/ppt-master/workflows/create-template.md)): builds reusable `brand`, `style`, `layout`, or `deck` workspaces. Raw PPTX cannot enter Generate as a template workspace — run Create Template first, or route raw PPTX + new content to Edit Native PPTX.
  - **Edit Native PPTX** ([`edit-native-pptx.md`](skills/ppt-master/workflows/edit-native-pptx.md)): `pptx_to_svg.py --roundtrip` workspace preserving unchanged slides byte-for-byte (also used for notes/narration/timings/transitions with `rebuilt=0`).
- **Core authoring references**: always-on SVG contract in [`shared-standards-core.md`](skills/ppt-master/references/shared-standards-core.md); canvas sizes in [`canvas-formats.md`](skills/ppt-master/references/canvas-formats.md); bundled icons in [`templates/icons/README.md`](skills/ppt-master/templates/icons/README.md); tool flags and pipeline reference in [`svg-pipeline.md`](skills/ppt-master/scripts/docs/svg-pipeline.md). Conditional modules (`svg-effects.md`, `native-shape-authoring.md`, `native-data-interface.md`, `pptx-structure-interface.md`, supporting stages) load only on their documented triggers.

## Required Conventions

- **Style rules**: keep prompts under `skills/ppt-master/references/`, Python under `skills/ppt-master/scripts/`, and prose consistent with their surrounding files.
- **Prompt layers & ownership**: one owner per cross-file rule; craft and minimal authoring contract in prompts, enforced grammar and importer behavior in [`scripts/docs/`](skills/ppt-master/scripts/docs/).
- **Markdown language**: one language per file matching its siblings; non-English text in an English file only as quoted content (trigger text, sample values, rendered labels, proper nouns), never as rule wording. Never hard-code chat reply language.

## Compatibility Boundary

- This repository is a workflow/skill package, not an app scaffold. Do not create `.worktrees/`, CI, or mandatory branches unless requested. Tests live only in `skills/ppt-master/scripts/tests/`.
- On conflict with a generic coding skill, [`skills/ppt-master/SKILL.md`](skills/ppt-master/SKILL.md) wins inside this repository.
