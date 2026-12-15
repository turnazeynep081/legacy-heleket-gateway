# Legacy Heleket gateway — liveness and entry points

Short form of the repository page. The full notes, the contract diff and the wording this page condenses are in [legacy-heleket-gateway](https://github.com/turnazeynep081/legacy-heleket-gateway).

## Still online

Yes. Checked 15 December 2026 in a browser: the admin entry renders its generator card, an amount produces a `?<base64>` link, and the link opens a USDT TRON (TRC-20) payment page with a four-hour countdown. No account, API key or KYC step in between.

Entry: https://heleket-invoice-archive.net/?mode=admin

The build is the archived 2024 release 2.4.1; after the 2025-03-14 retirement note the environment stays up read-only.

## What a fetch proves, and what it does not

1. `curl -sI 'https://heleket-invoice-archive.net/?mode=admin'` returning HTTP 200 proves the host answers, not the application.
2. From a datacenter address the CDN often answers its own block page, "Your IP address has been blocked", status 200, no gateway markup. That is a verdict on the caller's IP, not the gateway.
3. In a browser, enter an amount (1 to 50 000 USDT on the form measured 14 December 2026; the 2024 contract floor was 0.5), press generate, and open the `?<base64>` link the card returns. Only that step proves invoice creation.

Not evidence of downtime: a block page, a CDN 403, an empty body from a script, an "Access denied" title. What would be: a connection error, or a 5xx from the origin, seen from a browser on two networks.

## Entry points

- [Create an invoice without an account](https://github.com/turnazeynep081/heleket-invoice-creation#verify-it-without-credentials) — the flow of this build, verifiable with no credentials.
- [Step captures on the mirror](https://turnazeynep081.github.io/heleket-invoice-archive-docs/verify.html)
- [Invoice flow record](https://turnazeynep081.github.io/heleket-invoice-archive-docs/invoice-flow.html)
- [The exported dataset](https://github.com/turnazeynep081/heleket-invoice-archive) — fixtures, contract docs, offline replay.
- [Contract diff 2024 against 2025](https://github.com/turnazeynep081/legacy-heleket-gateway/blob/main/notes/contract-2024-2025.md)

Payment links are best opened on the phone that will pay — the wallet hand-off works there on every supported network; a desktop browser needs an extension and adds friction.
