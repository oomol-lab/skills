---
name: oo-flatkey
description: "Flatkey (flatkey.ai). Use this skill for ANY Flatkey request — reading, creating, and updating data. Whenever a task involves Flatkey, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Flatkey"
  author: "OOMOL"
  version: "1.0.0"
  services: ["flatkey"]
  icon: "https://static.oomol.com/logo/third-party/flatkey.svg"
---

# Flatkey

Operate **Flatkey** through your OOMOL-connected account. This skill calls the `flatkey` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Flatkey. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "flatkey" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "flatkey" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `create_image` — Create a paid image from a prompt, or edit, combine, and follow reference images. Waits for the finished image, which can take a few minutes, and returns its download address. If the call ends without an answer, the order may still have been accepted, so do not repeat it blindly. [write]
- `create_video` — Start a paid video generation from a prompt, a first and last frame, or reference images and videos. Returns a task ID at once; the video itself takes minutes, so check get_video about every 15 seconds. If the call ends without an answer, the order may still have been accepted, so do not repeat it blindly. [write]
- `get_balance` — Get the balance that is left on the account and what has been used, in US dollars.
- `get_video` — Get the status of a video task and, once it is completed, the download address of the video.
- `list_models` — List the models that the API key can use, optionally only those of one type.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Flatkey state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Flatkey is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/flatkey
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Flatkey homepage: https://flatkey.ai
- API documentation: https://docs.flatkey.ai
