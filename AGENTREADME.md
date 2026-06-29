# Agent Guide

This repository contains a Codex skill for OpenSCAD parametric model generation. Treat `openscad-parametric-generation/` as the product and keep changes focused on making the skill more useful, reliable, and testable.

## Core Rules

- Preserve the skill structure expected by Codex:
  - `openscad-parametric-generation/SKILL.md`
  - `openscad-parametric-generation/agents/openai.yaml`
  - optional `assets/`, `references/`, `scripts/`, `examples/`, and `generated/`
- Keep `SKILL.md` lean. Put detailed domain material in `references/` and route to it from `SKILL.md`.
- Keep generated OpenSCAD native and standalone unless a library is clearly justified.
- Use millimetres by default.
- Prefer source files, examples, templates, and validation logs over binary exports in git.

## Generated Model Standard

Every generated model package should contain:

- `model.scad`
- `README.md`

The `.scad` file must:

- Start with a short description comment.
- Expose top-level Customizer-style parameter groups.
- Define `eps = 0.01` or similar.
- Include `assert()` checks for invalid dimensions.
- Use modules for meaningful subparts.
- Use functions only for pure calculations.
- Keep printable bottoms on `Z = 0` unless documented.
- Make cutters extend through targets.
- Avoid mixed 2D/3D booleans.
- Avoid coincident faces and zero-thickness geometry.
- End with exactly one final `model();` call or equivalent final assembly call.

The README must document:

- Purpose
- Parameters
- Assumptions
- Print notes
- Export commands
- Validation status
- Dependencies, if any

## Validation

Use the bundled scripts from the repository root:

```bash
openscad-parametric-generation/scripts/find_openscad.sh
openscad-parametric-generation/scripts/validate_scad.sh path/to/model.scad
openscad-parametric-generation/scripts/render_stl.sh path/to/model.scad path/to/output.stl
openscad-parametric-generation/scripts/render_png.sh path/to/model.scad path/to/output.png
```

If OpenSCAD is not discoverable, set:

```bash
export OPENSCAD_BIN="/path/to/OpenSCAD"
```

Do not claim a model is validated unless `validate_scad.sh` passes. If validation cannot run, say so in the model README.

## Skill Validation

Validate the skill metadata after editing `SKILL.md` or `agents/openai.yaml`:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py \
  openscad-parametric-generation
```

If that path does not exist, use the local Codex skill validator available in the environment.

## References

Load only the reference files needed for the task:

- General generation: `references/openscad_ai_knowledge_pack/14_ai_generation_protocol.md`
- Printability: `references/openscad_ai_knowledge_pack/12_3d_print_design_rules.md`
- Debugging: `references/openscad_ai_knowledge_pack/13_debugging_validation.md`
- Customizer parameters: `references/openscad_ai_knowledge_pack/09_customizer_parametric_inputs.md`
- Reusable patterns: `references/openscad_ai_knowledge_pack/15_common_model_patterns.md`
- Kit cards: `references/kit_card_design.md`

## Git Hygiene

- Do not commit generated `.stl`, `.3mf`, `.png`, or `.log` files unless the user explicitly wants release artifacts.
- Keep templates and source examples tracked.
- Do not rewrite or remove existing user-generated examples without checking whether they are part of a test case.
- If changing scripts, run `bash -n openscad-parametric-generation/scripts/*.sh`.

## Current Known Good Checks

Run these before handing off substantial changes:

```bash
bash -n openscad-parametric-generation/scripts/*.sh
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py openscad-parametric-generation
openscad-parametric-generation/scripts/validate_scad.sh openscad-parametric-generation/examples/mounting_plate/model.scad
openscad-parametric-generation/scripts/validate_scad.sh openscad-parametric-generation/generated/controller_enclosure/model.scad
```

## Product Direction

The differentiator is repeatable parametric editing. A user should be able to say "make it 20 mm wider, add vents, move the holes, and loosen the lid fit" and receive a small, understandable source edit rather than a full messy regeneration.
