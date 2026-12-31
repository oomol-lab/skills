---
name: oo-nuvemshop
description: "Nuvemshop (nuvemshop.com.br). Use this skill for ANY Nuvemshop request — reading, creating, updating, and deleting data. Whenever a task involves Nuvemshop, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Nuvemshop"
  author: "OOMOL"
  version: "1.0.0"
  services: ["nuvemshop"]
  icon: "https://static.oomol.com/logo/third-party/nuvemshop.svg"
---

# Nuvemshop

Operate **Nuvemshop** through your OOMOL-connected account. This skill calls the `nuvemshop` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Nuvemshop. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "nuvemshop" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "nuvemshop" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `adjust_variant_stock` — Adjust stock for one variant or all variants when body.id is omitted. [write]
- `apply_checkout_coupon` — Apply a coupon to an abandoned cart. [write]
- `cancel_order` — Cancel an order, notifying the customer and restocking by default. [destructive]
- `close_order` — Close an order. [destructive]
- `confirm_draft_order` — Convert a draft into an order, optionally checking stock and emailing the customer. [write]
- `create_category` — Create a new category. [write]
- `create_coupon` — Create a new coupon. [write]
- `create_customer` — Create a new customer. [write]
- `create_draft_order` — Create a new draft order. [write]
- `create_location` — Create a new location. [write]
- `create_order` — Create an order with line items, customer, billing and delivery details. [write]
- `create_product` — Create a new product. [write]
- `create_product_image` — Add a product image by URL or existing store media UUID. [write]
- `create_product_variant` — Create a new product variant. [write]
- `create_tracking_event` — Create a new tracking event. [write]
- `create_webhook` — Create a new webhook. [write]
- `delete_category` — Delete a category by ID. [destructive]
- `delete_coupon` — Delete a coupon by ID. [destructive]
- `delete_customer` — Delete a customer by ID. [destructive]
- `delete_draft_order` — Delete a draft order by ID. [destructive]
- `delete_fulfillment_order` — Delete a fulfillment order by ID. [destructive]
- `delete_location` — Delete a location by ID. [destructive]
- `delete_product` — Delete a product by ID. [destructive]
- `delete_product_image` — Delete a product image by ID. [destructive]
- `delete_product_variant` — Delete a product variant by ID. [destructive]
- `delete_tracking_event` — Delete a tracking event by ID. [destructive]
- `delete_webhook` — Delete a webhook by ID. [destructive]
- `get_abandoned_checkout` — Get a single abandoned checkout by ID.
- `get_category` — Get a single category by ID.
- `get_coupon` — Get a single coupon by ID.
- `get_customer` — Get a single customer by ID.
- `get_draft_order` — Get a single draft order by ID.
- `get_fulfillment_order` — Get a single fulfillment order by ID.
- `get_location` — Get a single location by ID.
- `get_order` — Get a single order by ID.
- `get_order_transaction` — Get one order transaction.
- `get_product` — Get a single product by ID.
- `get_product_by_sku` — Find the first product with a variant matching the SKU.
- `get_product_image` — Get a single product image by ID.
- `get_product_variant` — Get a single product variant by ID.
- `get_store` — Get the connected store settings.
- `get_tracking_event` — Get a single tracking event by ID.
- `get_webhook` — Get a single webhook by ID.
- `list_abandoned_checkouts` — List abandoned checkouts.
- `list_categories` — List categories.
- `list_coupons` — List coupons.
- `list_customers` — List customers.
- `list_draft_orders` — List draft orders.
- `list_fulfillment_orders` — List fulfillment orders.
- `list_inventory_levels` — List inventory levels at a location.
- `list_locations` — List locations.
- `list_order_edits` — List edits to an order.
- `list_order_transactions` — List transactions created by this app. For all transactions use get_order with aggregates=transactions.
- `list_order_value_changes` — List changes to an order total.
- `list_orders` — List orders.
- `list_product_images` — List product images.
- `list_product_variants` — List product variants.
- `list_products` — List products.
- `list_tracking_events` — List tracking events.
- `list_webhooks` — List webhooks.
- `open_order` — Reopen a closed order. [write]
- `set_default_location` — Make a location the default and reorder priorities. [write]
- `update_category` — Update an existing category. [write]
- `update_coupon` — Update an existing coupon. [write]
- `update_customer` — Update an existing customer. [write]
- `update_fulfillment_order` — Update an existing fulfillment order. [write]
- `update_location` — Update an existing location. [write]
- `update_order` — Update an existing order. [destructive]
- `update_product` — Update an existing product. [write]
- `update_product_image` — Update an existing product image. [write]
- `update_product_variant` — Update an existing product variant. [write]
- `update_product_variants` — Patch multiple existing variants of one product by variant ID. [write]
- `update_stock_price` — Update stock or prices for up to 50 variants grouped by product ID. [write]
- `update_tracking_event` — Replace a tracking event. Include current values for unchanged fields. [write]
- `update_webhook` — Update an existing webhook. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Nuvemshop state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Nuvemshop is not connected, or the connection expired or lacks a scope. Connect once (auth type: OAuth2) at:

  ```text
  https://console.oomol.com/connections/nuvemshop
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Nuvemshop homepage: https://www.nuvemshop.com.br
- API documentation: https://nuvemshop.dev/en-US/api/getting-started
