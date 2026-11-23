# script-tea

App locale per digitalizzare appunti manoscritti e annotazioni su slide (PDF): da pagina a IR strutturato, review umana, export Markdown e LaTeX.

## Problema

Gli appunti a mano (foglio o ink sulle slide) restano poco riutilizzabili. La riscrittura manuale è lenta; i tool cloud hanno limiti di privacy e costo; l’OCR generico spesso fallisce sulla calligrafia personale.

## Differenziazione

1. **Local-first** — runtime Ollama nativo o Docker locale (niente cloud obbligatorio in MVP)
2. **Annotazioni su slide** come first-class (separare/fondere stampato + handwriting)
3. **Output tipografico via app** — il modello emette IR JSON; Markdown/LaTeX li produce un renderer deterministico
4. **Personalizzazione handwriting** (LoRA da correzioni) — post-MVP; già in MVP si raccolgono le correzioni in review

## Stack previsto

| Area | Scelta |
|------|--------|
| Desktop | Electron (TypeScript) |
| UI | Vue 3 + PrimeVue + PrimeFlex (web in JavaScript all’inizio) |
| Core / API / inferenza | TypeScript / Node |
| Runtime modelli | Ollama **o** Docker locale |
| Persistenza | cartella progetto (PDF, IR, export) + SQLite (indice, job, settings) |

## Layout monorepo

```
packages/core         # pipeline, IR types, renderer MD/TeX
packages/inference    # InferenceClient + adapter ollama | docker
packages/api          # superficie comandi (HTTP e bridge IPC)
apps/web              # Vue 3 + PrimeVue
apps/desktop          # Electron shell
docker/               # api + web senza Electron
```

## Scope MVP

**In scope:** PDF → pagine → IR; tier modelli locali gestiti dall’app; coda job + progress; review side-by-side; export Markdown (+ LaTeX base); path Electron e Docker-web con lo stesso core.

**Fuori scope MVP:** BYOK/cloud, training LoRA automatico, merge intelligente di slide incrementali, temi renderer avanzati, worker Python, Tauri.

## Stato

Bootstrap documentazione e regole Cursor. Nessuna feature applicativa ancora implementata.

Decisioni di prodotto e architettura: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
