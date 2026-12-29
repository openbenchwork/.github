<p align="center">
  <img src="https://raw.githubusercontent.com/openbenchwork/.github/main/assets/openbenchwork-avatar.png" alt="Open Benchwork mark" width="96" height="96">
</p>

<h1 align="center">Open Benchwork</h1>

<p align="center"><strong>Open-source checks for the quiet failures of machine-learning systems.</strong></p>

<p align="center">
  <a href="https://openbenchwork.github.io/checks/"><strong>Browse all 150 checks →</strong></a>
</p>

## What this is

Open Benchwork is an independent, open-source lab publishing small, reproducible diagnostics for failures that pass ordinary tests: silent data loss, broken upgrades, missing retrieval results, corrupted masks, stale caches, agent side effects and more.

Every check is a standalone repository with pinned dependencies, deterministic local fixtures, a written evaluation standard and checked-in evidence. Most run on CPU, offline, with no model weights, paid APIs or credentials.

## Start with a problem

| Problem | Look here for |
| --- | --- |
| [Data & numeric surprises](https://openbenchwork.github.io/checks/?problem=data) | Dropped rows, silent coercions, precision loss and lost zeros |
| [Training & checkpoints](https://openbenchwork.github.io/checks/?problem=training) | Collation, optimizer state, checkpoints, schedulers, packing and restore drift |
| [Retrieval & RAG](https://openbenchwork.github.io/checks/?problem=retrieval) | Truncated embeddings, stale indexes, filter drift and citation mistakes |
| [Serving & evaluation](https://openbenchwork.github.io/checks/?problem=serving) | Metric accounting, thresholds, binding, caching and retry amplification |
| [Agents & tool use](https://openbenchwork.github.io/checks/?problem=agents) | Approval duplication, guardrail ordering, side effects and termination drift |
| [Images, documents & media](https://openbenchwork.github.io/checks/?problem=vision) | EXIF shifts, mask conversion, bit depth, PDF visibility and font shaping |
| [Platforms & supply chain](https://openbenchwork.github.io/checks/?problem=systems) | Backups, DNS, Git, locks, remote code and deployment safety |

## Six checks worth trying first

- [`collatecast`](https://openbenchwork.github.io/tools/collatecast/) — PyTorch `default_collate` silently narrows mixed numeric batches.
- [`dropany`](https://openbenchwork.github.io/tools/dropany/) — pandas `dropna` deletes rows over missing non-required columns.
- [`tailblind`](https://openbenchwork.github.io/tools/tailblind/) — stored chunks whose tail never reached the embedding.
- [`pplledger`](https://openbenchwork.github.io/tools/pplledger/) — sliding-window perplexity drops tokens a new window was meant to score.
- [`previewleak`](https://openbenchwork.github.io/tools/previewleak/) — redacted image datasets keep old EXIF thumbnails.
- [`finaleffects`](https://openbenchwork.github.io/tools/finaleffects/) — Pydantic AI upgrades activate tool side effects the old code skipped.

Or [browse all 150 checks](https://openbenchwork.github.io/checks/) by symptom, library or name.

## Evidence and limits

Each check ships at `v0.1.0` with its evaluation criteria in `GATE.md`, checked-in reports under `reports/`, reproducible tests and green main/tag CI. The [method page](https://openbenchwork.github.io/method/) explains the process and limits; the [field notes](https://openbenchwork.github.io/notes/) walk through controlled reproductions. Scope and synthetic-fixture limits are documented in each repository rather than hidden behind a badge.

## Website and licence

- Website source: [`openbenchwork/openbenchwork.github.io`](https://github.com/openbenchwork/openbenchwork.github.io)
- Site and catalogue data: Apache-2.0
