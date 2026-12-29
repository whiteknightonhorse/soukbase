# What the status numbers mean

`GET /api/v1/stats` and the page /status come from one function and always agree. No key. Counted at request time (`as_of`). Zero is shown as 0; a fact Soukbase does not measure is named, never guessed. Limits are in /docs/api.md.

## Fields

| Field | Meaning |
|---|---|
| `sellers_active` | Sellers with status `active`, by class: `first_party` (the operator's own wallets), `related` (declared as connected to the operator), `external` (every other seller: the wallet is not on the operator's list; Soukbase has not checked that the seller is independent of the operator). A seller that registered before the operator listed its wallet is moved from `external` to `first_party`, together with its orders, when the service next starts; no seller is ever moved to `external`. |
| `sellers_by_tier` | The same sellers, by class and tier T0 to T3 (tiers: /docs/trust.md). |
| `listings_live` | Listings in status `live` whose seller is active, by seller class. Paused, removed and pending listings are excluded. |
| `orders.external_orders` | Paid orders of external sellers. |
| `orders.external_unique_payers` | Distinct paying wallets behind `external_orders`. It is an upper bound of outside demand: a payer is left out only when its wallet is one of the operator's or is on the test-wallet list (see What is excluded). |
| `orders.related` | Paid orders of related sellers. |
| `orders.first_party` | Paid orders of first-party sellers. |
| `orders.dogfood_test` | Every order that is excluded from the four numbers above. |
| `approvals_decided` | Approval decisions taken so far. |
| `median_time_to_live_sec` | Median seconds from a listing's approval to the moment it went live. The text `"not measured"` until 20 approvals exist. |
| `not_measured` | Facts Soukbase does not measure yet: `fulfilment_rate`, `median_delivery_time`, `refund_rate`, `dispute_rate`. |

## What is excluded

The four main order numbers count only orders that are in live mode (`livemode` true), not flagged `is_test`, and not paid by one of the operator's own wallets or by a wallet on the test-wallet list that APIbase publishes at https://apibase.pro/policy/test-wallets.json. An order whose report carries an all-zero transaction hash is flagged `is_test` when it is stored, because no payment stands behind it. Soukbase reads that list once a day; a wallet that was on it stays excluded after it leaves the list. Sandbox purchases, test SKUs, the operator buying from its own shop and purchases from a listed test wallet go to `orders.dogfood_test` and nowhere else. Orders of a first-party seller stay under `first_party` whoever paid, unless they are test or sandbox orders. Each live-mode order has a receipt on /receipts that names its number (`stats_row`); sandbox orders are in `orders.dogfood_test` and have no receipt, so that number can be larger than the receipts show.

An order counts once the files service has reported the shop's signed order.paid; a later refund or dispute does not remove it from the count.

## Corrections

- 17 November 2026: from 15 November 2026 to 17 November 2026 `orders.external_orders` and `orders.external_unique_payers` showed 1. That order was paid from a test wallet of the APIbase team and should not have been counted. It was moved to `orders.dogfood_test`.
- 2026-12-23: from 11 November 2026 to 2026-12-23 `orders.first_party` included one order that was a check of the service, reported with an all-zero transaction hash and no payment. It was moved to `orders.dogfood_test`; its receipt stays and says it is a test.

## /healthz

`GET /healthz` is internal: it answers only on 127.0.0.1 and is not served from outside (a public request gets 404). Read the public numbers on /status or `GET /api/v1/stats`. Behind it, `/healthz` returns `ok`, `version` and `db`, plus counts only: `uptime_sec`, `jobs` (`due`, `running`, `dead`), `moderation` (`oldest_unchecked_min`, `llm_error_streak`), `webhook_signature_failures_1h` and `last_backup_at`.
