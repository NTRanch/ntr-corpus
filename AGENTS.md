# AGENTS.md — ntr-corpus-registry

## What this repo is

The provenance registry for the Nice Thoughts Ranch generated-media
corpus: a multi-lane library of studio-original images, animation,
video, Live2D, 3D, game assets, and manga produced to support the
studio's games and apps.

**This repository contains no media.** It holds the corpus's catalog,
standards, keeper registry, and per-item hashes — the records that
make every admitted item verifiable. Media is distributed separately
through gated Hugging Face datasets under the
[NiceThoughtsRanch](https://huggingface.co/NiceThoughtsRanch)
organization, behind an 18+ agreement gate and a
not-for-all-audiences tag.

Adult content notice (from the README): the corpus itself is 18+
material featuring fictional adult characters only. No real person
is depicted in any item. This registry is metadata about that corpus.

## Layout

- `_catalog/` — the normalized catalog (JSONL, versioned v1–v8)
  with per-version changelogs, dedupe dispositions, verdict
  overlays, and the keepers registry. Catalog v8: 601 rows —
  74 keeper, 82 accepted, 350 candidate, 86 rejected, 9 superseded.
  Every row carries its item's SHA-256, lifecycle state, rating,
  and provenance basis.
- `_standards/` — the rules the corpus is built under: the
  admission checklist (manifest complete, hash recorded, fictional
  adults only, license basis present), the corpus-factory contract,
  and the house standards for expressions, dialogue, and audio.
- `robots.txt` — root configuration.
- `flake.nix` / `flake.lock` — reproducible dev environment (fleet
  pin; devShell provides `git`).

## Build / test / run

No application build, test suite, or run entry point is present in
the evidence — this is a metadata registry, not a code package. Do
not invent build or test commands for it.

## Conventions

- Admission: an item enters a lane only as Tier P — studio-original
  production, or third-party material whose rights holder granted
  redistribution, verified per item and recorded in its manifest.
  No manifest, no admission.
- Internal-only reference material never enters a lane and is never
  uploaded anywhere. Rejected material is excluded on sight.
- Media access is via the gated per-lane datasets under the
  NiceThoughtsRanch Hugging Face organization; access requires
  accepting the gate agreement stated in the README (18+ / age of
  majority, fictional adults only, no real person depicted, no
  redistribution to minors, no use depicting real persons).

## Agent memory and skills

- Durable agent notes belong under `.agents/memory/` if that
  directory is introduced; check there before re-deriving facts.
- Repo-local skills, if added, live in the conventional skills slots
  (`.agents/skills/` for generic agents, `.claude/skills/` for
  Claude Code); none are present in the current tree.
