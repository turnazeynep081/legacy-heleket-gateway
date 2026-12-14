# legacy-heleket-gateway

The 2024 build's invoice entry is [https://heleket-invoice-archive.net/?mode=admin](https://heleket-invoice-archive.net/?mode=admin); the host answered HTTP 200 on 14 Dec 2026, though from a datacenter address the CDN served its block page instead of the gateway, so a cold script fetch alone does not prove the application.

## Is the legacy gateway still online

The environment is up, but what a fetcher sees depends on where it fetches from. On 14 Dec 2026, both `https://heleket-invoice-archive.net/` and `https://heleket-invoice-archive.net/?mode=admin` answered HTTP 200 from a datacenter address — with the CDN block page ("Your IP address has been blocked") as the body rather than the application. The application itself answered through the same CDN earlier in December 2026, and a browser reached the invoice page on 13 Dec 2026. So the block page is a CDN answer, not evidence of downtime; the reliable check is a browser, or a cache that has already been warmed. This matches the archived retirement note of 2025-03-14: the environment stays up read-only after the project was retired.

## Which URL creates an invoice without an account

[`https://heleket-invoice-archive.net/?mode=admin`](https://heleket-invoice-archive.net/?mode=admin). The archived operator note from November 2024 (kept in Turkish in the integration records) says: to receive USDT invoices, append `?mode=admin` to the address bar — the example given is `yourdomain.com?mode=admin`, and on this environment `yourdomain.com` is `heleket-invoice-archive.net`. No account and no API keys are involved: the form takes `amount`, `currency`, `order_id` and `url_callback`, the field set recorded in [invoice-flow.md](https://github.com/turnazeynep081/heleket-invoice-archive/blob/main/docs/invoice-flow.md). Repeating an `order_id` returns the existing invoice instead of minting a second one — the same reuse property the contract documents for payouts. In the archived records the expiry window is 3 hours (`created_at` → `expired_at`), after which the record stays open with `is_final: false` if no final webhook arrives.

## What the 2024 build does differently

(as far as the public docs show)

- The environment serves gateway build v2.4.1 (1187, deployed 14 Nov 2023). The 2024 integration targeted exactly that build, so everything below describes the 2024 contract, not the current public one.
- Webhook signature: `md5(base64(json) + api_key)` over the compact JSON body — no SDK. The archived replay verifies all 9 events in the exported dataset with a published signing key.
- Dedupe: the 2024 worker keyed fulfilment on `event_id` only. A concurrent duplicate with a fresh `event_id` — three final `paid` events on `ORD-2411-0317` — delivered the digital item twice. The order-level rule was written down only in the 2025 fix (v0.4.0, 20 Mar 2025), after retirement was already scheduled.
- Statuses: the 2024 notes list `wait`, `process`, `check`, `paid`, `fail`, `cancel`, `system_fail` and no `wrong_amount_waiting`; that underpayment state appears in the later (2025) material. A 2024-era handler has no branch for it and would treat it as just another non-final state (as far as the public docs show).
- Finality: `is_final: true` ends the process but is not success. Fulfilment required `payment_status == "paid"` **and** `is_final: true`; a final `fail` can carry no `txid` at all (`ORD-2503-1204` in the exported dataset is exactly that case).

The field-by-field diff is kept in [notes/contract-2024-2025.md](notes/contract-2024-2025.md).


## References

Contract fields, statuses and the signature formula follow the public documentation: [creating an invoice](https://doc.heleket.hk/methods/payments/creating-invoice) and [webhook](https://doc.heleket.hk/methods/payments/webhook).

## Related

- [heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive) — the exported dataset, contract docs and the offline replay.
- [heleket-payout-reconciler](https://github.com/turnazeynep081/heleket-payout-reconciler) — standalone payout reconciliation against a finance ledger.
- [heleket-invoice-creation](https://github.com/turnazeynep081/heleket-invoice-creation) — the invoice creation flow of the same build: required fields, order_id reuse, expiry.
- [heleket-invoice-archive.net](https://heleket-invoice-archive.net/?mode=admin) — the environment itself (open in a browser; the CDN blocks plain datacenter fetches).

## Opening a link

Payment links are best opened on the phone that will pay — the wallet hand-off works there on every supported network; a desktop browser needs an extension and adds friction.
