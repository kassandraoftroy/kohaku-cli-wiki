---
title: Kohaku CLI Wiki
order: 0
summary: Practical guide to kohaku-cli
---

Welcome! This is a practical user guide for **kohaku-cli**

This guide covers **v0.1.12+**.

> **Security advisory (6 December 2026):** The Ethereum Foundation says [BN254 should be treated as insecure](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning). Tornado Cash uses this curve; Railgun and Privacy Pools also depend on it. Read the advisory before using these protocols. It recommends that Tornado Cash users withdraw calmly in the coming weeks to fresh addresses they control.

Find the [github repository here](https://github.com/kassandraoftroy/kohaku-cli)

## What is kohaku-cli?

**kohaku-cli** is a bare bones Command Line Interface that can be used as a minimal Ethereum Wallet.

It exposes the main features of [kohaku](https://github.com/ethereum/kohaku) an SDK built by the Ethereum Foundation, containing tools for improving wallet privacy.

The goal of the CLI is to make it more practical and convenient for people to get strong privacy for their financial activity on Ethereum. This guide walks you through using the CLI to actually achieve that end.

Already have a wallet from before 0.1.0? Read [Upgrading to 0.1.0](./upgrading-to-0.1.0.html) for legacy notes, Railgun resync, and the new sync cache.

## Walkthrough

- [Install](./install.html) — installation guide
- [Create Wallet](./create.html) — create a new wallet
- [Set Env](./env.html) — set environment variables
- [Init Profile](./init-profile.html) — name + stealth inbox on index 0
- [Receive Funds](./receive.html) — receive funds from yourself or others
- [Check Balances](./balances.html) — see your balances
- [Activity](./activity.html) — see transactions submitted by this CLI
- [Shield Funds](./shield.html) — deposit into Tornado Cash
- [Unshield Funds](./unshield.html) — withdraw to a fresh address
- [Private Transfer](./private-transfer.html) — pay someone exact amount from private balance
- [Using Dapps](./dapps.html) — how to approach post-unshield interactions
- [Unshield Tail Calls](./tail-calls.html) — unshield and call a contract in one step
- [Transfer Funds](./transfer.html) — send ETH or ERC-20s
- [Transact Raw](./transact-raw.html) — submit dapp calldata from the CLI
- [Dapps in Browser](./dapps-with-browser.html) — last resort: clean browser wallet
- [Keeping activity delinked](./delinked.html) — habits that preserve privacy
- [Dust Management](./dust.html) — leftovers smaller than a Tornado note
- [Common Privacy Footguns](./footguns.html) — easy mistakes to avoid

## Appendix

- [Import Wallet](./import.html) — import an existing seed phrase
- [Upgrading to 0.1.0](./upgrading-to-0.1.0.html) — legacy notes, Railgun sync, and the new cache
- [Import Tornado Notes](./import-tornado-notes.html) — bring legacy Tornado notes into kohaku
- [Tornado Relayer Exit](./tornado-relayer-exit.html) — withdraw one classic Tornado note through a TORN relayer
- [Privacy Pools Ragequit](./ragequit.html) — exit an unapproved note to its depositor
- [Managing Ethereum Names](./managing-names.html) — renew, transfer, text records, website
- [Fetch Sync Cache](./fetch-sync-cache.html) — prefetch Tornado/Railgun sync history
- [Network Traffic](./network-traffic.html) — Tor vs clearnet, and how to audit contacts
- [Full Commands Reference](./commands.html) — full command reference (v0.1.11+)
