---
name: oo-loopling
description: "loopling (loopling.ai). Use this skill for ANY loopling request — reading, creating, updating, and deleting data. Whenever a task involves loopling, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "loopling"
  author: "OOMOL"
  version: "1.0.0"
  services: ["loopling"]
  icon: "https://static.oomol.com/logo/third-party/loopling.svg"
---

# loopling

Operate **loopling** through your OOMOL-connected account. This skill calls the `loopling` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected loopling. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "loopling" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "loopling" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `cancel_video` — Cancel a loopling video that is still waiting, at no charge. Once rendering has started, loopling refuses the cancellation and the video runs on. [destructive]
- `create_video` — Start a loopling video from a prompt, a first frame or reference media, and return it queued. The video is billed. Poll get_video with its id until the status is final, every 5 seconds or slower, and no more often than a tenth of estimated_seconds when the video carries it. Keep polling until a minute past deadline_at: a video that is no longer polled is still made and charged. Each request is tagged with the client name Oomol Connector. [write]
- `get_balance` — Retrieve the USD balance behind the connected loopling API key and the spending limit of the key.
- `get_video` — Retrieve a loopling video with its status and progress and, once it succeeded, a link to the file and what it cost. Poll at intervals of at least max(5, estimated_seconds / 10) seconds. Download the link without an Authorization header.
- `list_models` — List the loopling video models that take requests now, with the resolutions, aspect ratios, durations and frame images each one accepts. Free to call.
- `upload_image` — Upload an image from a public URL for use as a video frame. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change loopling state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — loopling is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/loopling
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- loopling homepage: https://loopling.ai/developers
- API documentation: https://loopling.ai/developers
