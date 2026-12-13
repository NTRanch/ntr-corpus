# AGENTS.md — ntr-corpus

## What this repo is

The NTRanch multi-media corpus (build tree). This tree is the source
of truth; Hugging Face mirrors the lanes.

Governing documents named by the README:

- Design: the `~/workspace` copy at
  `ntranch-hf-20261022/CORPUS-DESIGN.md` (sandbox) — the governing
  document. Register: IDEA-0081.
- Criteria layer: IDEA-0079.

## Layout

- Lanes: `images/`, `animation/`, `video/`, `live2d/`, `3d/`,
  `game-assets/`, `manga/` — plus `vocabulary/` and `_catalog/` at
  the root.
- `_standards/` — manifest template + admission checklist.
- `_internal-index/` — internal-only index (never uploaded).
- `_struck-*` directories — struck material, kept at the root under
  dated names.
- `robots.txt`, `.gitattributes`, `.gitignore` — root configuration.
- `flake.nix` / `flake.lock` — reproducible dev environment (fleet
  pin; devShell provides `git`).

## Build / test / run

No application build, test suite, or run entry point is present in
the evidence — this is a corpus tree, not a code package. Do not
invent build or test commands for it.

## Conventions

- Only Tier-P items (see the design document) enter a lane.
- Follow `_standards/` (manifest template + admission checklist) for
  admissions.
- `_internal-index/` is internal-only and never uploaded.
- HF mirrors the lanes; edits and admissions happen in this tree,
  the source of truth.

## Agent memory and skills

- Durable agent notes belong under `.agents/memory/` if that
  directory is introduced; check there before re-deriving facts.
- Repo-local skills, if added, live in the conventional skills slots
  (`.agents/skills/` for generic agents, `.claude/skills/` for
  Claude Code); none are present in the current tree.
