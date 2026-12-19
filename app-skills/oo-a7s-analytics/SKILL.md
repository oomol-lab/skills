---
name: oo-a7s-analytics
description: "A7s Analytics (a7s.ai). Use this skill for ANY A7s Analytics request — searching and reading data. Whenever a task involves A7s Analytics, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "A7s Analytics"
  author: "OOMOL"
  version: "1.0.0"
  services: ["a7s_analytics"]
  icon: "https://static.oomol.com/logo/third-party/a7s_analytics.svg"
---

# A7s Analytics

Operate **A7s Analytics** through your OOMOL-connected account. This skill calls the `a7s_analytics` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected A7s Analytics. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "a7s_analytics" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "a7s_analytics" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `get_ai_readers` — List automated AI crawlers, AI assistants, AI agents, and other bots reading an A7s Analytics (A7s.ai) site.
- `get_breakdown` — Get top dimension values (pages, sources, channels, campaigns, geographies, devices, AI agents, custom events, or traffic quality) for an A7s Analytics (A7s.ai) site.
- `get_cloudflare` — Get archived Cloudflare edge traffic, cache hit ratio, non-JS AI crawlers, and 4xx/5xx error paths for an A7s Analytics (A7s.ai) site with Cloudflare connected.
- `get_gsc` — Get Google Search Console organic search metrics, top queries, landing pages joined with A7s Analytics (A7s.ai) traffic and revenue, and automated SEO opportunity radars.
- `get_realtime` — Get human visitors and AI clients active in the last 5 minutes plus minute-by-minute activity for the last 30 minutes on an A7s Analytics (A7s.ai) site.
- `get_revenue` — Get net attributed revenue, orders, and refunds grouped by first-touch source, channel, landing page, or country for an A7s Analytics (A7s.ai) site.
- `get_sessions` — Get human session quality metrics (visits, views per visit, bounce rate, average duration, and engagement) with comparison period for an A7s Analytics (A7s.ai) site.
- `get_timeseries` — Get time-bucketed human and AI traffic series for an A7s Analytics (A7s.ai) site at hourly, daily, weekly, or monthly intervals.
- `get_top_stats` — Get headline visitors, page views, AI visits, AI share, AI-referred visitors, and net revenue with prior-period comparison for an A7s Analytics (A7s.ai) site.
- `list_sites` — List all sites accessible to the connected A7s Analytics (A7s.ai) workspace API key.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change A7s Analytics state — confirm the exact payload and effect with the user before running.**
- **Actions tagged `[destructive]` remove or overwrite data — always confirm the target and get explicit approval first.**

## First-time setup

These are **one-time** steps — do not repeat them on every call. Run a step only when a command fails for the matching reason.

- **`oo: command not found`** — install the oo CLI (other platforms: <https://cli.oomol.com/install-guide.md>):

  ```bash
  curl -fsSL https://cli.oomol.com/install.sh | bash    # macOS / Linux
  ```

  ```powershell
  irm https://cli.oomol.com/install.ps1 | iex           # Windows PowerShell
  ```

- **Not signed in / authentication error** — sign in to your OOMOL account once:

  ```bash
  oo auth login
  ```

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — A7s Analytics is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/a7s_analytics
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- A7s Analytics homepage: https://a7s.ai
- API documentation: https://a7s.ai/docs/api
