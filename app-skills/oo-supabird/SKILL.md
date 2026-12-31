---
name: oo-supabird
description: "SupaBird (supabird.io). Use this skill for ANY SupaBird request — reading, creating, updating, and deleting data. Whenever a task involves SupaBird, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "SupaBird"
  author: "OOMOL"
  version: "1.0.0"
  services: ["supabird"]
  icon: "https://static.oomol.com/logo/third-party/supabird.png"
---

# SupaBird

Operate **SupaBird** through your OOMOL-connected account. This skill calls the `supabird` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected SupaBird. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "supabird" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "supabird" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `create_draft` — Save a draft in SupaBird. Nothing is published or scheduled. This is the right choice unless the user asked to schedule. [write]
- `get_account` — Check the connection and get the SupaBird account behind the API key.
- `get_job` — Get the status of a job that schedule_post or schedule_draft returned. Jobs are kept for one hour.
- `get_post` — Get one post with its status and its public URL on every network.
- `list_drafts` — List drafts that are not scheduled.
- `list_published_posts` — List published posts with their public URLs.
- `list_scheduled_posts` — List posts that are waiting to be published.
- `list_social_sets` — List social sets and the social accounts connected to each.
- `schedule_draft` — Schedule an existing draft to be published publicly. The draft keeps its text, media, and social set. Only use it when the user asked to schedule. [write]
- `schedule_post` — Schedule a new post to be published publicly on the user's social accounts. Only use it when the user asked to schedule; otherwise use create_draft. If the call ends without an answer, check list_scheduled_posts before sending it again. [write]
- `unschedule_post` — Cancel a scheduled post on every network. A post that has not gone out moves back to drafts; a scheduled repost is cancelled. [destructive]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change SupaBird state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — SupaBird is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/supabird
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- SupaBird homepage: https://supabird.io
- API documentation: https://api.supabird.io/v1/docs
