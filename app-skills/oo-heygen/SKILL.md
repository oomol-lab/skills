---
name: oo-heygen
description: "HeyGen (heygen.com). Use this skill for ANY HeyGen request — reading, creating, updating, and deleting data. Whenever a task involves HeyGen, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "HeyGen"
  author: "OOMOL"
  version: "1.0.7"
  services: ["heygen"]
  icon: "https://static.oomol.com/logo/third-party/HeyGen.svg"
---

# HeyGen

Operate **HeyGen** through your OOMOL-connected account. This skill calls the `heygen` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected HeyGen. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "heygen" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "heygen" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `create_folder` — Create a workspace folder for generated videos. [write]
- `delete_asset` — Delete an uploaded asset. [destructive]
- `delete_video` — Delete a video by ID. [destructive]
- `generate_template_video` — Render a video using template variables. [write]
- `generate_video` — Render an avatar, image, cinematic shot or multi-scene video. [write]
- `get_asset` — Get an uploaded asset by ID.
- `get_avatar_group` — Read an avatar group and its training status.
- `get_avatar_look` — Check a look, its supported engines and default voice.
- `get_current_user` — Get the current user and remaining balance or credits for their billing plan.
- `get_folder` — Check a folder by ID, including its trash status.
- `get_template` — Read template scenes and variable defaults before rendering.
- `get_video_status` — Check rendering progress and get video links or failure details.
- `list_assets` — List a workspace member's uploaded assets.
- `list_avatar_groups` — List avatar groups before selecting a look.
- `list_avatar_looks` — Find looks to use as avatar_id in videos.
- `list_templates` — List templates available for API rendering.
- `list_videos` — List videos by folder or title.
- `list_voices` — Find narration voices. Choose public to search the HeyGen library.
- `upload_asset` — Upload an image, video, audio, PDF or SRT file to HeyGen. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change HeyGen state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — HeyGen is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/heygen
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- HeyGen homepage: https://www.heygen.com
- API documentation: https://developers.heygen.com/
