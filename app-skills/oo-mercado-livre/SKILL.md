---
name: oo-mercado-livre
description: "Mercado Livre (mercadolivre.com.br). Use this skill for ANY Mercado Livre request — reading, creating, updating, and deleting data. Whenever a task involves Mercado Livre, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Mercado Livre"
  author: "OOMOL"
  version: "1.0.0"
  services: ["mercado_livre"]
  icon: "https://static.oomol.com/logo/third-party/mercado_livre.png"
---

# Mercado Livre

Operate **Mercado Livre** through your OOMOL-connected account. This skill calls the `mercado_livre` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Mercado Livre. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "mercado_livre" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "mercado_livre" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `add_item_description` — Add a first description to an existing listing. [write]
- `answer_question` — Send a public answer to a buyer question. [write]
- `create_item` — Publish a listing using category-specific fields and the seller's listing model. [write]
- `get_category` — Get a category, its ancestry, children and listing settings.
- `get_item` — Get listing details including price, stock and variations.
- `get_item_description` — Get the plain text description of a listing.
- `get_item_prices` — Get prices for a listing, including quantity pricing when available.
- `get_items` — Fetch up to 20 listings and inspect individual response codes.
- `get_me` — Get the connected Mercado Livre account.
- `get_order` — Get order details and shipment reference.
- `get_question` — Get a buyer question and its answer.
- `get_shipment` — Get shipment status, delivery and tracking details.
- `get_shipment_costs` — Get shipping costs for the sender and receiver.
- `list_categories` — List top-level categories for a site.
- `list_category_attributes` — List supported and required category attributes.
- `list_shipment_history` — List changes to the shipment status over time.
- `list_shipment_items` — List items included in a shipment.
- `list_sites` — List Mercado Livre marketplaces and site codes.
- `predict_category` — Suggest listing categories from a product title.
- `search_my_items` — Search the connected seller's listings by status or SKU.
- `search_orders` — Search the connected seller's orders by status, dates or keyword.
- `search_questions` — Find buyer questions for the connected seller.
- `update_item` — Change listing fields such as price or stock. This can also close or delete a listing. [destructive]
- `update_item_description` — Replace the existing listing description. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Mercado Livre state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Mercado Livre is not connected, or the connection expired or lacks a scope. Connect once (auth type: OAuth2) at:

  ```text
  https://console.oomol.com/connections/mercado_livre
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Mercado Livre homepage: https://www.mercadolivre.com.br/
- API documentation: https://developers.mercadolivre.com.br/pt_br/
