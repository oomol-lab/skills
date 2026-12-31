---
name: oo-gmicloud
description: "GMI Cloud (gmicloud.ai). Use this skill for ANY GMI Cloud request — reading, creating, and updating data. Whenever a task involves GMI Cloud, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "GMI Cloud"
  author: "OOMOL"
  version: "1.0.0"
  services: ["gmicloud"]
  icon: "https://static.oomol.com/logo/third-party/gmicloud.svg"
---

# GMI Cloud

Operate **GMI Cloud** through your OOMOL-connected account. This skill calls the `gmicloud` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected GMI Cloud. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "gmicloud" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "gmicloud" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `create_chat_completion` — Create a non-streaming GMI Cloud chat completion, optionally with tool calling.
- `get_video_model` — Retrieve one GMI Cloud video model with its parameters. Read it before building a video request payload.
- `get_video_request` — Retrieve the status of a GMI Cloud video request and, once it succeeds, the result in outcome.
- `list_models` — List the GMI Cloud language models available to the connected API key.
- `list_video_models` — List the GMI Cloud video model ids available to the connected API key.
- `submit_video_request` — Queue an asynchronous GMI Cloud video request, which may be billed. Poll get_video_request, passing the returned request_id as requestId, for the status and result. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change GMI Cloud state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — GMI Cloud is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/gmicloud
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- GMI Cloud homepage: https://www.gmicloud.ai
- API documentation: https://docs.gmicloud.ai/inference-engine/ie-intro
