---
name: oo-proxy-monster
description: "proxy.monster (proxy.monster). Use this skill for ANY proxy.monster request — searching and reading data. Whenever a task involves proxy.monster, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "proxy.monster"
  author: "OOMOL"
  version: "1.0.0"
  services: ["proxy_monster"]
  icon: "https://static.oomol.com/logo/third-party/proxy_monster.svg"
---

# proxy.monster

Operate **proxy.monster** through your OOMOL-connected account. This skill calls the `proxy_monster` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected proxy.monster. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "proxy_monster" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "proxy_monster" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `get_account` — Get the connected proxy.monster account with its balance and the scopes of the API token.
- `get_proxy_list` — Get ready-to-use proxy lines for a service, with optional country targeting and sticky sessions on gateway products. The lines contain credentials unless format is host_port.
- `get_quote` — Price a proxy order without buying anything. residential needs gb; isp and datacenter need quantity and country; unlimited needs mbps and days; rotating_datacenter needs days; ipv6 needs threads.
- `get_service` — Get one proxy service with its connection details, including the proxy username and password.
- `get_usage` — Get daily traffic and request counts for the whole account or for one service.
- `list_products` — List the proxy products with their prices, billing terms, countries and stock.
- `list_services` — List the proxy services of the account, with their status, expiry and traffic.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change proxy.monster state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — proxy.monster is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/proxy_monster
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- proxy.monster homepage: https://proxy.monster
- API documentation: https://dashboard.proxy.monster/api/v1/openapi.json
