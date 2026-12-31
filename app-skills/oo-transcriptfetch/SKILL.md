---
name: oo-transcriptfetch
description: "TranscriptFetch (transcriptfetch.com). Use this skill for ANY TranscriptFetch request — searching and reading data. Whenever a task involves TranscriptFetch, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "TranscriptFetch"
  author: "OOMOL"
  version: "1.0.0"
  services: ["transcriptfetch"]
  icon: "https://static.oomol.com/logo/third-party/transcriptfetch.svg"
---

# TranscriptFetch

Operate **TranscriptFetch** through your OOMOL-connected account. This skill calls the `transcriptfetch` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected TranscriptFetch. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "transcriptfetch" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "transcriptfetch" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `get_credits` — Get the credits left on the TranscriptFetch account the connected API key belongs to. Free to call.
- `get_transcript` — Get the transcript of a video from a YouTube, TikTok or Instagram link, a YouTube video id or a direct media file link. Reads the caption track when there is one; otherwise it can transcribe the audio, which costs more credits and may take a while for long media.
- `list_channel_videos` — List the videos a channel or creator has published, newest first, one page at a time. Works for a YouTube channel, a TikTok profile and an Instagram profile.
- `list_playlist_videos` — List the videos in a YouTube or TikTok playlist, one page at a time.
- `search_videos` — Search for videos by keyword on YouTube, TikTok or Instagram. Each result's url can be passed to get_transcript. Read one page at a time and pass the returned cursor for the next.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change TranscriptFetch state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — TranscriptFetch is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/transcriptfetch
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- TranscriptFetch homepage: https://transcriptfetch.com
- API documentation: https://transcriptfetch.com/docs
