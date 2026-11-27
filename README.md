# script-tea

Local-first app to digitize handwritten notes and slide annotations (PDF): page → structured IR → human review → Markdown / LaTeX export.

## Status

**Design phase.** Product and architecture decisions are settled; application code is not implemented yet.

## Problem

Handwritten notes (on paper or ink on slides) are hard to reuse. Manual rewriting is slow; cloud tools raise privacy and cost concerns; generic OCR often fails on personal handwriting.

## Differentiation

1. **Local-first** — native Ollama or local Docker (no required cloud in the MVP)
2. **Slide annotations as first-class** — separate / merge printed content and handwriting
3. **Typographic output in the app** — the model emits IR JSON; Markdown and LaTeX are produced by a deterministic renderer
4. **Handwriting personalization** (LoRA from corrections) — post-MVP; the MVP already collects corrections during review

## Planned stack

| Area | Choice |
|------|--------|
| Desktop | Electron (TypeScript) |
| UI | Vue 3 + PrimeVue + PrimeFlex (web in JavaScript at first) |
| Core / API / inference | TypeScript / Node |
| Model runtime | Ollama **or** local Docker |
| Persistence | project folder (PDF, IR, exports) + SQLite (index, jobs, settings) |

## Planned monorepo layout

```
packages/core         # pipeline, IR types, MD/TeX renderer
packages/inference    # InferenceClient + ollama | docker adapters
packages/api          # command surface (HTTP and IPC bridge)
apps/web              # Vue 3 + PrimeVue
apps/desktop          # Electron shell
docker/               # api + web without Electron
```

## MVP scope

**In scope:** PDF → pages → IR; local model tiers managed by the app; async job queue + progress; side-by-side review; Markdown export (+ basic LaTeX); Electron and Docker-web paths sharing the same core.

**Out of scope for MVP:** BYOK / cloud, automatic LoRA training, smart incremental-slide merge, advanced renderer themes, Python workers, Tauri.
