# AGENTS.md

Instructions for coding agents working in this repo.

## This project

Follow the repo's own docs for app-specific work:

- [README.md](README.md) — project overview
- Keep `graphify-out/graph.json` in git; ignore the rest of `graphify-out/`.

This repo has no other agent instruction files.

## Shared playbook

For UI, Unraid, Docker, and release work that isn't specific to this app, consult the private central reference: https://github.com/vyazovich/build-playbook

- `vendor/unslop/` (and `templates/design-tokens.css`) for UI reviews. Use it to catch generic AI-looking screens and to borrow spacing, type, and color rules. Keep each project's real brand colors.
- `vendor/graphify/` for the Graphify source, README, and architecture notes. Keep its Apache 2.0 license files with that tree.
- `lessons/` before deploy, Docker DNS, GitHub credentials, backups, Prisma, Dependabot, PWA push, Stripe, Microsoft 365, or release work.
- `lessons/graphify.md` at the start of a run, before exploring a repo. Graphify is installed in this agent's own environment, not on Unraid and not on Max's computer. On a Grok Build cloud machine, install it if `graphify` is missing: if `uv` is missing, `curl -LsSf https://astral.sh/uv/install.sh | sh`; then `export PATH="$HOME/.local/bin:$PATH"` and `uv tool install graphifyy`. If `.cursor/rules/graphify.mdc` is missing, run `graphify install --project --platform cursor` from the repo root and commit that rule when this repo should carry it. If `graphify-out/graph.json` exists, run `graphify update .`; otherwise `graphify extract . --code-only` and `graphify cluster-only . --no-label`. Then query the graph (`graphify query`, `graphify path`, `graphify explain`, `graphify def`, `graphify callers`) before broad file searches. After editing code, run `graphify update .`.
- `lessons/public-app-security.md` before exposing a staff app, accepting uploads, or adding a webhook or short PIN.
- `lessons/mobile-tables-and-nav.md` before building a list, a quote or invoice table, or a header nav.
- `lessons/paired-app-contracts.md` when this repo calls or serves another app's API. Document the route in the backend's `docs/API.md` first.
- `lessons/shared-report-template.md` before adding any report or PDF: every report uses the project's one shared report template, never a one-off layout. Start from `templates/report-pdf/`.
- `templates/website-sections/` for public sites: `general-business/` for service, MSP, consulting, or trade sites; `rental-business/` for equipment, fleet, vehicle, or venue rental sites.
- `lessons/github-actions-ci.md` and `templates/ci.yml` when starting a repo.
- `unraid/README.md` (the Unraid playbook) and `templates/unraid/` for Unraid stacks, User Scripts update jobs, and NPM; `templates/` for Unraid install/update scripts and a compose file that builds with `network: host` and healthchecks `/api/health`.

For apps that use the UI kit (`templates/ui-kit/`), also paste `ui-kit/ui-rules.AGENTS.md.snippet` so new pages use the primitives and tokens and the `ui-guard` test stays green.
