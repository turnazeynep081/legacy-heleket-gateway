# legacy-heleket-gateway

The 2024 build's invoice entry is [https://heleket-invoice-archive.net/?mode=admin](https://heleket-invoice-archive.net/?mode=admin); the host answered HTTP 200 on 14 Dec 2026, though from a datacenter address the CDN served its block page instead of the gateway, so a cold script fetch alone does not prove the application.

## Still online: is the legacy gateway up?

Yes — checked 15 December 2026 in a browser. The entry rendered its generator card, an amount of `15` was entered, the generate button returned `https://heleket-invoice-archive.net/?MTUuMDB8MTc5NzI5NjAxNQ`, and that URL opened a USDT TRON (TRC-20) page for $15.00 with the usual four-hour countdown. No sign-up, key or KYC step stood between the amount and the invoice.

Checking it yourself, in order:

1. `curl -sI 'https://heleket-invoice-archive.net/?mode=admin'` → HTTP 200. That proves the host answers, not the application.
2. Read the body. From a datacenter address the CDN frequently answers its own block page, "Your IP address has been blocked", status 200, no gateway markup. That page is a verdict on the caller's IP, not on the gateway: the same URL serves the application to a browser in the same minute.
3. In a browser, enter an amount — 1 to 50 000 USDT on the form measured 14 December 2026; the 2024 contract floor was 0.5 — press generate, and the card answers with a `?<base64>` link that opens the payment page. Only this step proves invoice creation.

Recorded dates behind the verdict: 14 December 2026 the host answered HTTP 200 on both `/` and `/?mode=admin` and, from a datacenter address, the body was the block page; 13 December 2026 a browser reached the invoice page; 15 December 2026 the whole path above was walked in a browser. This matches the archived retirement note of 2025-03-14 — the environment stays up read-only after the project was retired.

Not evidence of downtime: a block page, a CDN 403, an empty body from a script, an "Access denied" title. What would be: a connection error, or a 5xx from the origin, seen from a browser on two networks.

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


## Same notes on other surfaces

The liveness notes above are mirrored, with the step captures, on the documentation mirror: [verify.html](https://turnazeynep081.github.io/heleket-invoice-archive-docs/verify.html) and [invoice-flow.html](https://turnazeynep081.github.io/heleket-invoice-archive-docs/invoice-flow.html). The same entry points in short form are the wiki pages of this repository, source kept in [`wiki/`](wiki/) and served at [wiki](https://github.com/turnazeynep081/legacy-heleket-gateway/wiki). The invoice creation flow of this build, and how to run the check without an account, is in [heleket-invoice-creation](https://github.com/turnazeynep081/heleket-invoice-creation#verify-it-without-credentials).

## References

Contract fields, statuses and the signature formula follow the public documentation: [creating an invoice](https://doc.heleket.hk/methods/payments/creating-invoice) and [webhook](https://doc.heleket.hk/methods/payments/webhook).

## Related
- [heleket-duplicate-webhooks](https://github.com/turnazeynep081/heleket-duplicate-webhooks) — the resend and fresh-duplicate case, with the crash-after-claim walkthrough.


- [heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive) — the exported dataset, contract docs and the offline replay.
- [heleket-payout-reconciler](https://github.com/turnazeynep081/heleket-payout-reconciler) — standalone payout reconciliation against a finance ledger.
- [heleket-invoice-creation](https://github.com/turnazeynep081/heleket-invoice-creation) — the invoice creation flow of the same build: required fields, order_id reuse, expiry.
- [heleket-invoice-archive.net](https://heleket-invoice-archive.net/?mode=admin) — the environment itself (open in a browser; the CDN blocks plain datacenter fetches).

## Opening a link

Payment links are best opened on the phone that will pay — the wallet hand-off works there on every supported network; a desktop browser needs an extension and adds friction.
