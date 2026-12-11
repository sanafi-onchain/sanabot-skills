# Skills Reference

Every skill the Sanabot gateway exposes, with its input contract, what it returns, and the scope your API key must carry.

Errors come back as MCP `tools/call` results with `isError: true` and a short message — your agent will surface those naturally.

---

## `get_net_worth`

- **Scope:** `read:wallet`
- **Input:** none
- **Returns:** Total net worth in USD plus a breakdown by asset.

## `get_holdings`

- **Scope:** `read:wallet`
- **Input:** none
- **Returns:** Array of non-zero token positions — symbol, amount, USD value, 24h change. Dust positions (amount = 0) are filtered out.

## `get_account`

- **Scope:** `read:wallet`
- **Input:** none
- **Returns:** `{ wallet_address, email, chain }`. Internal identifiers are intentionally not exposed.

## `get_price`

- **Scope:** `read:prices`
- **Input:** `{ symbol?: string }` — token ticker, alphanumeric, max 16 chars. Omit for the full catalog.
- **Returns:** Current USD price + 24h change for one token, or the full catalog when no symbol given.

## `get_supported_tokens`

- **Scope:** `read:wallet`
- **Input:** none
- **Returns:** Catalog of tradeable tokens — symbol, mint address, decimals, gasless eligibility.

## `get_notifications`

- **Scope:** `read:notifications`
- **Input:** none
- **Returns:** Your recent notification feed (deposits, withdrawals, card alerts, etc.).

## `get_transaction_history`

- **Scope:** `read:transactions`
- **Input:**
  - `context?: 'crypto' | 'card'` — filter by source. Omit for both.
  - `page?: number` — 1-based, default `1`.
  - `limit?: number` — items per page, default `20`, max `100`.
- **Returns:** Paginated transactions across crypto wallet activity and card spending.

## `get_card`

- **Scope:** `read:card`
- **Input:** none
- **Returns:** Card metadata — `type`, `status`, `last4`, `expirationMonth`, `expirationYear`. Never includes the full PAN or CVV (use `get_card_sensitive`); cardholder PII and internal card identifiers are not returned.

## `get_card_sensitive`

- **Scope:** `read:card_sensitive` (dedicated opt-in scope — NOT granted by `read:card`, `read`, or `read:all`)
- **Input:** none
- **Returns:** The active card's **full PAN + CVV** plus `last4`, `expirationMonth`, `expirationYear`. `null` when there's no active card. Sensitive — agents should call this **only on an explicit user request** for their full card details and must not persist or repeat the values. Cardholder PII (name/phone/address) is still not returned.

## `get_card_balance`

- **Scope:** `read:card`
- **Input:** none
- **Returns:** Card spending power — credit limit, pending charges, posted charges, balance due, available USD. Full PAN/CVV are not included here (use `get_card_sensitive`); cardholder PII is stripped before the response leaves the Sanafi API.

---

## `card_deposit`

- **Scope:** `write:card_deposit`
- **Prerequisite:** Agent signing must be enabled on the user's wallet (one-time setup in the Sanafi dashboard). Phase 1 supports USDC as the deposit token only.
- **When to use:** User wants to top up, fund, or deposit to their Sanafi card balance.
- **When NOT to use:** User wants to withdraw from their card — that requires the Sanafi app.
- **Input:**
  - `amount: string` — amount in USDC as a decimal string (strictly positive; values ≤ 0 are rejected at validation).
  - `idempotency_key?: string` — optional UUID; auto-generated if omitted. Reuse the same key to safely retry after a network error.
- **Returns:** After the MCP gateway unwraps the `{ success, data }` envelope, the agent receives:

  ```jsonc
  {
    "status": "submitted",
    "signature": "<base58 transaction signature>"
  }
  ```

  Surface the confirmation to the user in plain language — e.g. "Your deposit of X USDC was submitted. Transaction: `<signature>`."

- **Common errors:** The gateway surfaces `error.message` from the upstream response body. These are the exact strings the agent will see:

  | HTTP status | Message | What to tell the user |
  | --- | --- | --- |
  | `401` | `Missing API key context` | "Your API key isn't recognized — regenerate at https://sana.bot/gateway/app/api-keys." |
  | `403` | `Agent signing not enabled for this user` | "Enable agent signing in the Sanafi dashboard first, then try again." |
  | `403` | `Transaction exceeds per-transaction cap` | "This deposit exceeds your agent's per-transaction spending cap. Raise the cap in the dashboard." |
  | `403` | `Transaction exceeds daily cap` | "This deposit exceeds your agent's 24-hour spending cap. Wait for the window to reset or raise the cap in the dashboard." |
  | `404` | `Card deposit address unavailable` | "Your card deposit address couldn't be resolved. Check that your card is active in the Sanafi app." |
  | `502` | `Signing service unavailable` | "Sanafi's signing service hit an error. Retry with the same idempotency key." |

---

## `wallet_swap`

- **Scope:** `write:swap`
- **Prerequisite:** Agent signing must be enabled on the user's wallet (one-time setup in the Sanafi dashboard). Input must be a token Sanafi has a USD price for; the swap will reject inputs without one so per-tx caps remain enforceable.
- **When to use:** User wants to swap, exchange, trade, convert, rebalance, or DCA into a token.
- **When NOT to use:**
  - User wants to send tokens to an external wallet — not available through Sanabot.
  - User wants to swap a token Sanafi doesn't price — explain that we can't enforce per-tx USD caps for unsupported tokens, so the swap is rejected.
  - Requested `output_mint` is not on the agent's allowlist (default: Sanafi's active supported-tokens catalogue; user can override per-agent in the dashboard).
- **Input:**
  - `input_mint: string` — Any token Sanafi has a USD price for. The swap rejects tokens with no price so the per-tx USD cap can be enforced.
  - `output_mint: string` — mint address of the desired output token. Must be on the agent's allowlist.
  - `amount_in: string` — amount of the input token to swap as a decimal string (strictly positive; values ≤ 0 are rejected at validation).
  - `idempotency_key?: string` — optional UUID; auto-generated if omitted. Reuse the same key to safely retry after a network error.

  > The swap allowlist is **not** a tool input — the gateway's input schema is strict and accepts only the four fields above. The allowlist is an agent-level setting configured in the dashboard (defaults to Sanafi's active supported-tokens catalogue); the BE enforces it against `output_mint`.
- **Returns:** After the MCP gateway unwraps the `{ success, data }` envelope, the agent receives:

  ```jsonc
  {
    "status": "success" | "failed" | "pending",
    "signature": "<base58 transaction signature>",
    "in_amount": "<decimal string, e.g. \"50\">",
    "out_amount": "<decimal string | null>",
    "error": "<short text you can show the user>",   // failed, and pending with a code
    "code": "<stable code, e.g. \"SWAP_SLIPPAGE_EXCEEDED\">" // same
  }
  ```

  | `status` | Meaning | What to do |
  | --- | --- | --- |
  | `success` | The swap landed. | "Your swap of X USDC went through. Transaction: `<signature>`." `out_amount` is a best-effort bonus when non-null. |
  | `pending` | Not confirmed yet. It may still land (`code: SWAP_STILL_CONFIRMING`, or no code). | **Don't call `wallet_swap` again.** Tell the user it's still confirming, share `signature`, and check the wallet's activity before any new swap. |
  | `failed` | Nothing was swapped. `code` says why: `SWAP_QUOTE_EXPIRED`, `SWAP_SLIPPAGE_EXCEEDED` or `SWAP_FAILED`. | Show `error`. A new swap with a new `idempotency_key` is safe. |

- **Common errors:** The gateway surfaces `error.message` from the upstream response body. These are the exact strings the agent will see:

  | HTTP status | Message | What to tell the user |
  | --- | --- | --- |
  | `401` | `Missing API key context` | "Your API key isn't recognized — regenerate at https://sana.bot/gateway/app/api-keys." |
  | `403` | `Agent signing not enabled for this user` | "Enable agent signing in the Sanafi dashboard first, then try again." |
  | `400` | `Input token not supported for agent swap (USD price unavailable)` | "That token isn't on Sanafi's supported list — try a token Sanafi knows the price of." |
  | `403` | `Output token not on agent allowlist` | "That output token isn't on your agent's allowlist. Add it in the dashboard under this key's settings." |
  | `403` | `Transaction exceeds per-transaction cap` | "This swap exceeds your agent's per-transaction spending cap. Raise the cap in the dashboard." |
  | `403` | `Transaction exceeds daily cap` | "This swap exceeds your agent's 24-hour spending cap. Wait for the window to reset or raise the cap in the dashboard." |
  | `502` | `Signing service unavailable` | "Sanafi's signing service hit an error. Retry with the same idempotency key." |
  | `504` | `Your swap is still confirming. Check your activity in a minute before trying again.` | Same as `pending`: don't swap again until the wallet's activity shows it didn't land. |

---

## Tips for prompting

- **Ask in natural language.** "What did I spend on my card this month?" picks the right skill automatically.
- **Don't pass the API key in your prompt.** The agent already has it via the MCP config.
- **If a skill isn't available yet,** the agent will explain that and point you to the Sanafi app for the flow.
