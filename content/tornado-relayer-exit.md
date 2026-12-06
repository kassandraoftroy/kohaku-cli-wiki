---
title: Tornado Relayer Exit
order: 19.5
section: appendix
summary: Withdraw one classic Tornado note through a TORN relayer
---

Tornado `unshield` normally uses the paymaster. Since v0.1.10, you can explicitly choose a **classic TORN relayer** to withdraw one note from an original Tornado pool. This route does not use a paymaster or an EIP-7702 executor.

Read the [BN254 security advisory](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning) before interacting with Tornado. For privacy, withdraw to a fresh address you control, never to the address you deposited from.

## Dry-run, then broadcast

Choose **one original-pool denomination** as the amount leaving the pool. For example, to withdraw a single 0.1 ETH note to your next fresh wallet address:

```bash
kohaku unshield --protocol tornado --exit-mode relayer --next --amount-formatted 0.1
```

Read the preview. It shows the pool amount, relayer fee, **net amount the recipient receives**, recipient address, and selected relayer. If those look right, add `--broadcast`:

```bash
kohaku unshield --protocol tornado --exit-mode relayer --next --amount-formatted 0.1 --broadcast
```

Here `0.1 ETH` is the **gross note amount**, so the recipient receives **less than 0.1 ETH** after the quoted fee. You can use `--to 0xYourFreshAddress` instead of `--next`; keep control of that address. The note can be legacy, imported, or signature-derived.

## What this mode accepts

- Exactly one note from an **original Tornado pool**. Extended denominations and combinations of notes cannot use this route.
- An explicit `--amount-formatted` or `--amount-wei` equal to that pool's denomination. `--amount-max` and interactive `max` are unavailable.
- `unshield --protocol tornado` only. `private-transfer`, `transfer --from tornado`, and `--tail-calls` do not support relayer mode.

Relayer availability and token support depend on the live relayers. The CLI requires a relayer with at least 500 TORN staked, then selects randomly using stake and fee weights rather than always choosing the cheapest quote. It also checks the fee before preparing the withdrawal proof. If no suitable relayer is available, the command fails; it does not switch an uncertain submission to the paymaster route.

The CLI sends the proof over Tor by default and waits for a successful on-chain receipt with the matching pool withdrawal before reporting completion. **A relayer job ID alone does not mean the withdrawal succeeded.** If submission is unconfirmed, check the reported job and transaction hash and your encrypted [`activity`](./activity.html) record before preparing another exit from the same note. An uncertain withdrawal may still land later.

For extended denominations, multi-note withdrawals, or tail calls, see [Unshield Funds](./unshield.html) for the default paymaster route.
