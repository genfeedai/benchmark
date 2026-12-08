# AGENTS.md — Genfeed Benchmark

Public image and video model benchmark (`@genfeedai/benchmark`, AGPL-3.0). Results render at `genfeed.ai/benchmark`.

## Rules

- Never hand-edit derived files (`data/seasons/*.json` ladders or `data/tasks.json`). Regenerate them with `bun run ladder` and `bun run build:index` and verify with `bun run validate` in CI or a cloud container.
- Never put private customer names, internal credentials, or reference product names into public tasks, fixtures, or commits.
- When `schema/index.ts` or `tasks/` changes, sync the pinned consumer in `genfeed.ai` (`scripts/content-eval`) and verify `apps/marketing/app/(public)/benchmark/`.
- Pin all GitHub Actions in `.github/workflows/` to full commit SHAs.
- Open a draft pull request against `master`; never push directly to `master`.
