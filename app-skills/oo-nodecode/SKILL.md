---
name: oo-nodecode
description: "Nodecode (nodecode.ai). Use this skill for ANY Nodecode request — reading, creating, and updating data. Whenever a task involves Nodecode, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Nodecode"
  author: "OOMOL"
  version: "1.0.0"
  services: ["nodecode"]
  icon: "https://static.oomol.com/logo/third-party/nodecode.svg"
---

# Nodecode

Operate **Nodecode** through your OOMOL-connected account. This skill calls the `nodecode` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Nodecode. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "nodecode" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "nodecode" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `classify` — Answer named questions about a text with probabilities instead of prose, using the Decide v1 classifier. Each question is answered on its own, so ask independent ones in one call.
- `create_chat_completion` — Create a non-streaming Nodecode chat completion, optionally with tool calling. Cyber v1 is DeepSeek V4.1 Flash with its refusals removed, intended for authorized security testing.
- `generate_image` — Generate one PNG image from a prompt with Image v1, wait for it and save it to transit file storage. Each image is billed. [write]
- `get_usage` — Retrieve what the connected Nodecode account has left: its plan's requests and its balance.
- `list_models` — List the Nodecode models with their kind, context length and prices.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Nodecode state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Nodecode is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/nodecode
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Nodecode homepage: https://nodecode.ai
- API documentation: https://nodecode.ai/docs
