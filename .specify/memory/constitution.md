# Azure AI Lab Constitution

## Core Principles

### I. Public, free, personal (NON-NEGOTIABLE)
Every artifact is public and free to use. Work is done as an individual, under Komal's own name and GitHub. No employer code, data, prompts, client names or tenants. All cloud work runs on a personal Azure subscription. No company branding of any kind.

### II. Research that can fail
Each project states its hypotheses before running anything (in `research.md`). Results are published whether they confirm or disprove the hypothesis. Vendor claims are tested, not repeated. Negative and null results get the same write-up as positive ones.

### III. Reproducible from a clean subscription
`azd up` (or one documented command) stands the project up from zero. Dependencies and model versions are pinned. Seeds are fixed for any sampled eval. Datasets ship with a data card stating source, licence and consent. `azd down` tears it all down.

### IV. Cost-capped
A budget alert exists on the subscription before the first deploy. Every paid run has a hard cap in code and logs its cost. Prefer serverless and scale-to-zero. Delete resources after each experiment.

### V. Simplest thing that works
Stdlib and platform features before new dependencies. No abstraction without a second use. Each project ships one runnable check (test or `make verify`) for its core logic.

### VI. Every project produces community output
A project is done only when it has: a public repo with README and architecture diagram, one blog post (site, Medium, Microsoft Tech Community, Dev.to), one talk or demo video, and a row in `azure-mvp-contributions.csv` with date, URL and metric.

## Stack and Security

- Python 3.12 with `uv`. Microsoft Agent Framework for agents. Official `azure-ai-*` SDKs. Bicep through `azd`. Azure Container Apps or Functions for hosting.
- Auth: managed identity and Entra ID. No API keys in the repo or in env files that get committed. Secrets live in Key Vault or local `.env` (gitignored).
- Model names, API versions and regions are checked against current Microsoft docs (Context7 / Microsoft Learn) at plan time, never from memory.

## Workflow

- Spec Kit flow per project: `/speckit-specify` -> `/speckit-clarify` -> `/speckit-plan` -> `/speckit-tasks` -> `/speckit-implement`.
- Conventional Commits. Komal is the only author; no AI co-author trailers.
- Public text (READMEs, posts, PR bodies) never names AI tooling used to build it.

## Governance

This constitution overrides other practices in this repo. Amendments are a PR that updates this file, bumps the version and states why.

**Version**: 1.0.0 | **Ratified**: 2026-12-20 | **Last Amended**: 2026-12-20
