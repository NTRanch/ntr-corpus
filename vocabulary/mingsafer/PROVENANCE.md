# PROVENANCE — MingSafeR/anime_porn_image_prompts

## Source

- Hugging Face dataset: `MingSafeR/anime_porn_image_prompts`
  (https://huggingface.co/datasets/MingSafeR/anime_porn_image_prompts)
- License (dataset card): **Apache-2.0** — verified on the live card 2026-10-22.
- Downloaded: 2026-10-22 via `huggingface_hub.snapshot_download`
  (public repo, no auth). Files: `prompts_anime_None_20250916T021021Z.jsonl`
  + `README.md` (the repo's `tupanpromptscq.py` was intentionally not fetched).

## Content verified on download

- **2,000,000 records**, text-only (no images). Strict 3-field schema per record:
  `prompt`, `negative_prompt`, `style` (="anime").
- Consent marker: every sampled record (5/5 random, seed 7) opens with
  "consenting adult subject, explicit sexual content, 25+" — the card-mandated
  marker is present as documented.
- File SHA-256 (first 16): `d45ae06a0579f08c` (1,220,169,238 bytes).

## Estate role

Adopted 2026-10-22 (Owner delegation) as the **A3 seed prompt vocabulary**
(A3 = `strobe-lora-corpus`, the curated captioned training set for the
Strobe LoRA program). Text vocabulary only — grammar and tag co-occurrence
for caption authoring. It contributes zero images and zero weights.

## Boundaries

- Apache-2.0 covers the prompt TEXT. It does not grant rights over any image
  ever generated from these prompts.
- Tier: **I (internal-only)** working material. It never ships as-is to any
  public repo; A3's published captions are our own authored text.
- The consent marker is load-bearing: any prompt derived from this vocabulary
  for corpus use keeps an equivalent adult-consent framing.
