# CLAUDE.md — ntr-corpus-registry

Read `AGENTS.md` first — it is the primary instruction file for this
repository. Do not assume another instruction file was auto-loaded.
If anything here conflicts with `AGENTS.md`, surface the conflict
instead of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Skills discovery: Claude Code skills for this repo, if added, live
  under `.claude/skills/`; none are present in the current tree.
- Memory: durable notes belong under `.agents/memory/` if that
  directory is introduced; check there before re-deriving facts.
- There is no build or test suite to run for verification; verify
  registry edits against the `_standards/` admission checklist and
  the per-item manifest/hash records in `_catalog/`.
- This repo holds metadata only — never add media files to it.
