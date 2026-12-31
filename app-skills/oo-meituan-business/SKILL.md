---
name: oo-meituan-business
description: "Meituan Business (developer.meituan.com). Use this skill for ANY Meituan Business request — searching and reading data. Whenever a task involves Meituan Business, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Meituan Business"
  author: "OOMOL"
  version: "1.0.0"
  services: ["meituan_business"]
  icon: "https://static.oomol.com/logo/third-party/meituan_business.svg"
---

# Meituan Business

Operate **Meituan Business** through your OOMOL-connected account. This skill calls the `meituan_business` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Meituan Business. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "meituan_business" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "meituan_business" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `business_license_ocr_recognition` — Recognize the fields of a business license image with Meituan Vision AI OCR.
- `common_infomation_ocr_recognition` — Extract named fields from a general image with Meituan Vision AI information extraction.
- `datetime_current_time` — Get the current time in a requested time zone and format from Meituan Time Service.
- `datetime_holiday_info` — Look up whether a date is a public holiday and return its holiday name with Meituan Time Service.
- `datetime_is_leap_year` — Check whether a year is a leap year with Meituan Time Service.
- `dish_generation` — Generate a food image from a text prompt with Meituan Vision AI.
- `food_business_license_ocr_recognition` — Recognize the fields of a food business license image with Meituan Vision AI OCR.
- `get_city_forecast_weather` — Get the fifteen-day weather forecast for a latitude and longitude from Meituan Weather.
- `get_city_real_time_weather` — Get the current real-time weather for a latitude and longitude from Meituan Weather.
- `get_short_forecast_weather` — Get the short-term weather forecast for a latitude and longitude from Meituan Weather.
- `hair_dressing` — Edit the hairstyle in one or more images with Meituan Vision AI.
- `identity_card_ocr_recognition` — Recognize the fields of an identity card image with Meituan Vision AI OCR.
- `image_beautify` — Beautify an image with Meituan Vision AI.
- `image_label` — Label the content of an image with Meituan Vision AI.
- `image_super_resolution` — Increase the resolution of an image with Meituan Vision AI.
- `intelligent_image_segmentation` — Segment the main subjects in an image with Meituan Vision AI.
- `manicure` — Edit the nail style in one or more images with Meituan Vision AI.
- `ocr_image_recognition` — Extract requested text and visual fields from an image with Meituan Vision AI OCR.
- `quality_score_recognition` — Score the visual quality of an image with Meituan Vision AI.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Meituan Business state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Meituan Business is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/meituan_business
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Meituan Business homepage: https://developer.meituan.com/zh/v2/dev/doc
- API documentation: https://developer.meituan.com/zh/v2/dev/doc
