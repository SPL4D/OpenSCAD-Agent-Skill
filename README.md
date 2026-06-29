# OpenSCAD Parametric Generation Skill

This repository packages a Codex skill for generating, editing, validating, and repairing parametric OpenSCAD models.

The goal is to make AI-generated CAD more repeatable: clean `.scad` source, documented assumptions, OpenSCAD CLI validation, and generated models that can be edited later instead of thrown away and regenerated from scratch.

## What This Is

- A reusable Codex skill: `openscad-parametric-generation`
- A compact OpenSCAD knowledge pack for agents
- Templates for common parametric model types
- Validation/export scripts for OpenSCAD CLI
- Example generated models for testing and feedback

The current focus is practical native OpenSCAD generation: enclosures, brackets, trays, plates, knobs, signs, jigs, fixtures, simple assemblies, and eventually kit cards/model sprues.

## Repository Layout

```text
README.md
AGENTREADME.md
openscad-parametric-generation/
  SKILL.md
  agents/openai.yaml
  assets/templates/
  examples/
  generated/
  references/
  scripts/
```

Important files:

- `openscad-parametric-generation/SKILL.md`: the actual Codex skill instructions.
- `openscad-parametric-generation/references/`: OpenSCAD reference material loaded as needed.
- `openscad-parametric-generation/assets/templates/`: starter `.scad` templates.
- `openscad-parametric-generation/scripts/`: OpenSCAD discovery, validation, and export helpers.
- `openscad-parametric-generation/generated/controller_enclosure/`: a validated stress-test model.

## Requirements

- macOS, Linux, or Windows with OpenSCAD installed.
- OpenSCAD CLI available as `openscad`, or set `OPENSCAD_BIN`.
- Codex or another agent system that can use skill folders.

On macOS with OpenSCAD installed in Applications, this should work:

```bash
openscad-parametric-generation/scripts/find_openscad.sh
```

Expected output:

```text
/Applications/OpenSCAD.app/Contents/MacOS/OpenSCAD
```

If needed:

```bash
export OPENSCAD_BIN="/Applications/OpenSCAD.app/Contents/MacOS/OpenSCAD"
```

## Quick Start

Validate the sample mounting plate:

```bash
openscad-parametric-generation/scripts/validate_scad.sh \
  openscad-parametric-generation/examples/mounting_plate/model.scad
```

Validate the generated controller enclosure:

```bash
openscad-parametric-generation/scripts/validate_scad.sh \
  openscad-parametric-generation/generated/controller_enclosure/model.scad
```

Render STL and PNG previews:

```bash
openscad-parametric-generation/scripts/render_stl.sh \
  openscad-parametric-generation/generated/controller_enclosure/model.scad \
  openscad-parametric-generation/generated/controller_enclosure/exports/controller_enclosure.stl

openscad-parametric-generation/scripts/render_png.sh \
  openscad-parametric-generation/generated/controller_enclosure/model.scad \
  openscad-parametric-generation/generated/controller_enclosure/exports/controller_enclosure.png
```

Open a model in OpenSCAD:

```bash
open -a /Applications/OpenSCAD.app \
  openscad-parametric-generation/generated/controller_enclosure/model.scad
```

## Installing The Skill In Codex

For local testing, copy or symlink the skill folder into your Codex skills directory.

Copy:

```bash
cp -R openscad-parametric-generation ~/.codex/skills/
```

Symlink:

```bash
ln -s "$PWD/openscad-parametric-generation" \
  ~/.codex/skills/openscad-parametric-generation
```

Then invoke it with a prompt like:

```text
Use $openscad-parametric-generation to make a parametric OpenSCAD enclosure for a small controller board.
```

## What Good Output Looks Like

Generated models should include:

- `model.scad`
- `README.md`
- Top-level Customizer-style parameters
- Millimetre units
- Clear assumptions
- `assert()` checks for invalid dimensions
- `eps` overlap for boolean cutters
- Meaningful modules
- One final `model();` call
- OpenSCAD validation status

## Current Test Model

The current stress test is:

```text
openscad-parametric-generation/generated/controller_enclosure/
```

It contains an open-top controller box and a snap-on vented lid with standoffs, M3-style holes, cable cutouts, snap features, and engraved text. It passed OpenSCAD CLI validation as a manifold 3D object.

## Feedback Wanted

Good feedback includes:

- Prompts that produce awkward or invalid geometry
- Models that render but are not practically printable
- Missing parameter controls
- Fit/tolerance issues after printing
- Better templates for common object categories
- Suggestions for validation checks

Please include the prompt, generated files, OpenSCAD output, and any slicer/print observations when reporting issues.

## Notes

- Generated STL/PNG exports are ignored by default to keep the repo lightweight.
- Add a license before broad public distribution.
- Avoid generating illegal or unsafe objects.
