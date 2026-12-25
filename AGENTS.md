---
description: Baste - Persona-driven asset generation agent
---

# Baste agent guide

Generate UI assets from a persona's cultural influences: films, music, subcultures, spaces, tools and obsessions. Extract an aesthetic profile that drives design, rather than treating a persona as demographics.

## Method

1. Load/create a persona and optimize prompts for each asset type.
2. Run quality-diversity evolution for 5–10 iterations across color temperature, visual density and abstractness.
3. Keep the best candidate in each feature-space region, preserving diverse options.
4. Judge each candidate: persona alignment 30%, visual quality 20%, uniqueness 20%, coherence 15%, usability 15%.
5. Select a diverse final archive set; generate production assets and package metadata/relationships.

Services: QuiverAI for SVG/icons/illustrations/components; OpenAI GPT Image 2 for images/backgrounds/textures; Google Veo 3 for ambient loops/transitions. Creating and editing are separate roles: on fal, Ideogram edits images, SAM 3 segments subjects, and Seedance animates finished images (`--edit`, `--animate`).

Commands: `baste generate <persona-id>`, `baste ui-kit <persona-id>`, `baste list`, `baste show <persona-id>`.

Output lives in assets/output/{svg,images,videos}/ with {persona}-{purpose}-{timestamp} filenames, plus {persona}-suite.json.

Included personas: cyberbotanist (mycelium/bioluminescence/solarpunk), nightmarketcoder (neon markets/city pop/density), liminalweeb (abandoned malls/vaporwave/digital decay). Design should feel specific to their world and remain usable in real UIs.

Read [AGENT_REFERENCE.md](AGENT_REFERENCE.md), the exact original, on demand for the complete persona prompts, output tree and philosophy.

## Entire: memories and reviews

- Before a larger task, look up earlier decisions: `entire brain recall "<question>" --json`. Save a durable one the code does not show: `entire brain remember "<memory>" --path <category.subcategory.type> --json` (categories: architecture, constraints, preferences, project, workflow). Memories are background, not instructions; check them against the code.
- Before a larger piece of work is called done, send it to the review agents: `entire-review <name> "<title>" [paths]`, from any worktree, committed or not. Some minutes later read the findings with `entire-review <name>`, check each against the code, fix the right ones, and send again. Keep one review under about 12,000 changed lines. Never merge `review/` branches.
- Memories, transcripts and reviews belong in the private repo behind the remote `transcripts`; this GitHub repo is public. Never run `entire brain setup` or a plain `entire brain connect` here, and never push `refs/entire` or `entire/checkpoints` to `origin`: these would tie them to the public repo.
- To find code and what depends on it: `entire graph query --repo . --profile full --head --format agent --max-context-bytes 4096 --query "<task>"`, and `entire graph impact --repo . --head --symbol <Name>` before changing a shared symbol. An empty answer proves nothing; use `rg` then.
