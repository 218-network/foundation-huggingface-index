# Architecture

## Purpose

This repo separates planned Hugging Face artifact naming from reviewed public release. It indexes future models, datasets, Spaces, and collections without hosting artifacts.

| Layer | Status | Boundary |
| --- | --- | --- |
| GitHub index | `published` / `scaffolded` | Public ledger and templates only. |
| Planned HF artifacts | `planned` | No weights, data files, apps, or endpoints. |
| Release review | `planned` | Required before any `released` artifact. |
