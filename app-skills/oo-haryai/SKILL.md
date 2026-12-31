---
name: oo-haryai
description: "HaryAI (haryai.com). Use this skill for ANY HaryAI request — reading, creating, and updating data. Whenever a task involves HaryAI, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "HaryAI"
  author: "OOMOL"
  version: "1.0.0"
  services: ["haryai"]
  icon: "https://static.oomol.com/logo/third-party/haryai.svg"
---

# HaryAI

Operate **HaryAI** through your OOMOL-connected account. This skill calls the `haryai` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected HaryAI. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "haryai" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "haryai" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `create_video_task` — Start a Seedance or Kling video task from text, a first and last frame, or, on Seedance only, reference images, videos and audio, and return its id. The task is billed. If the outcome of a call is unknown, look for the task with list_video_tasks before creating it again. [write]
- `create_wan_video_task` — Start a HappyWan or Wan 3.0 video task from text, a first and last frame, or reference media, and return its id. The task is billed, so do not repeat a call whose outcome is unknown without checking the account's usage first. [write]
- `generate_image` — Generate images from a prompt, or edit reference images, and wait for the result. Each image is billed. GPT-Image returns image bytes, which are saved to transit file storage. [write]
- `get_video_task` — Retrieve a Seedance or Kling video task with its status and, once it succeeded, the video URL.
- `get_wan_video_task` — Retrieve a HappyWan or Wan 3.0 video task with its status and, once it succeeded, the video URL.
- `list_models` — List the video and image generation models the connected HaryAI key can use, with their limits and prices. Read it before creating a task. Free to call.
- `list_video_tasks` — List the account's Seedance and Kling video tasks of the last 7 days, newest first.
- `render_video_draft` — Render a succeeded 480p draft at 1080p, keeping its prompt, media, duration and ratio, and return the id of the new task. The task is billed. If the outcome of a call is unknown, look for the task with list_video_tasks before creating it again. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change HaryAI state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — HaryAI is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/haryai
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- HaryAI homepage: https://haryai.com/en
- API documentation: https://haryai.com/en/docs/video
