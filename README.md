# TrustLens Compliance — Matrix

A sample customer agent built on [PlayPulse](https://github.com/srikanthlogic/PlayPulse) (the Google Play sentiment API), demo set 2. Demo customer org: `trustlens-compliance` — this repository is that customer's agent codebase, with its own OpenCode session (see `opencode.json` / `AGENTS.md`) and a live showcase at <https://srikanthlogic.github.io/trustlens-compliance-agent/> (the agent-generated dashboard, also in `showcase/`).

## What it does

Builds a per-country trust matrix for ~60 finance/health apps: availability across 10 storefronts, permission counts and data-safety presence in 8 countries, then deep-dives the highest-risk apps with exports and 1-star paging. Risk scores are this agent's own documented heuristic over API data.

Calls per full run: lists discovery · availability (1cr/app for all countries) · details+permissions+datasafety per country · exports + 1★ paging for the worst-risk apps. On the order of two thousand credits per full run.

The API returns review text, scores and listing metadata; analysis and scoring happen in this repo's code. Reviewer names are never written to outputs.

## Run it

No dependencies — Node >= 22 built-ins only.

```bash
export PLAYPULSE_API_KEY=gpa_<prefix>_<secret>   # never commit this
node agent.mjs --dry-run   # prints the plan + credit estimate, no API calls
node agent.mjs             # live run -> showcase/ (report, dashboard, dataset) + telemetry.jsonl appended
```

Behaviour contract (PlayPulse agent guide: https://gplayapiv2.fly.dev/llms.txt): check `GET /v2/me/credits` first; on 402 stop and report (never retry-loop); on 429/504 honour `Retry-After` with backoff. Long runs are budget-guarded and flush telemetry incrementally, but do not checkpoint paging/audit state — an interrupted run restarts and re-spends. Adding checkpoint/resume is the known next improvement (flagged by this repo's own OpenCode session).

## Outputs

- `showcase/` — the agent's live report(s), dashboard HTML, dataset (CSV where applicable), and `telemetry.jsonl` (per-call: path, status, latency, credits from `X-Credits-Charged`, attempts; no keys or reviewer identity)
- `index.html` — the GitHub Pages showcase (the agent-generated dashboard)

## License

MIT (this customer agent code). The PlayPulse API service it calls is AGPL-3.0-only; see its repository for terms.
