![Quantum Shield Privacy Wallet — Monero, Zcash, Base and post-quantum research](privacy-wallet-banner.png)

# Quantum Shield

**Privacy Wallet · Chrome extension · Web wallet · Security tools**

[Website](https://quantumsshield.com/) · [X](https://x.com/quantumsshield) · [Telegram Chat](https://t.me/QuntumsShield) · [Telegram Channel](https://t.me/QuntumShield)

Quantum Shield brings together a privacy-focused, self-custodial wallet and public security tools for examining websites and on-chain data.

[Use Quantum Shield](https://quantumsshield.com/) · [Safety Center](https://quantumsshield.com/safety) · [Wallet tools](https://quantumsshield.com/tools) · [White paper](WHITEPAPER.md)

## Quantum Shield Privacy Wallet

**A privacy-focused, self-custodial wallet experience for your browser.**

Monero and Zcash are at the centre of our wallet development, with secondary Base support. Use the compact Chrome extension or explore the web wallet, with guides for recovery, networks, assets and privacy.

**[Chrome extension ↗](https://chromewebstore.google.com/detail/quantum-shield-privacy-wa/fgkbgbfglpelglmfajgdefhgpiihakae) · [Open web wallet ↗](https://quantumsshield.com/wallet/preview/) · [Wallet guide ↗](https://quantumsshield.com/wallet/docs/)**

| Wallet experience | Explore |
| --- | --- |
| Ownership & recovery | Create or restore a wallet, protect it with a password and keep an encrypted backup. |
| Networks & assets | Switch networks, review balances and activity, and manage supported assets. |
| Privacy tools | Learn about Monero privacy and Zcash shielded addresses, memos and viewing keys. |
| Creator connection | Create an ambassador profile, share a personal referral link and follow reviewed points. |

**Release scope:** The wallet is in beta. Chrome Store and web releases can differ; check the [current guide](https://quantumsshield.com/wallet/docs/#welcome) for supported operations and transfer availability. Base transactions remain public; post-quantum protection is a research direction, not a current guarantee.

[Wallet overview](https://quantumsshield.com/wallet/) · [Ambassador programme](https://quantumsshield.com/ambassadors/)

---

[Read the Privacy Wallet overview](PRIVACY-WALLET.md)

The **Privacy Wallet** manages a wallet; the **Wallet Scanner** below is a separate read-only tool for public blockchain data.

## What you can use today

| Live product | What it does |
| --- | --- |
| [Website Code + AI Review](https://quantumsshield.com/safety#deep) | Reviews a bounded selection of public website source for warning signs, with evidence and limitations. |
| [Domain Reputation](https://quantumsshield.com/safety) | Checks reported threats and suspicious URL patterns. |
| [Wallet Scanner](https://quantumsshield.com/tools?product=wallet) | Reads native balance, account type, nonce, and source-block evidence. |
| [Token Check](https://quantumsshield.com/tools?product=token) | Reads contract-reported token metadata and supply. |
| [Wallet Compare](https://quantumsshield.com/tools?product=compare) | Compares two addresses at the same block on one selected network. |
| Wallet Activity | Displays recent Ethereum and Base explorer activity with available public labels. |
| Image File Check | Checks supported image file headers locally; it is not an antivirus scan. |

Wallet Scanner, Token Check, and Wallet Compare support **Ethereum, Base, BNB Chain, Arbitrum, and Polygon**. Public beta tools are free within usage limits and require no owner account. Paste a public address or connect a compatible browser wallet; these checks do not request a signature.

An unflagged result is not proof of safety. Website review does not execute every interaction or simulate wallet transactions. Wallet snapshots are not quantum-safety certifications. Availability depends on public data providers.

## Documentation

- [Privacy Wallet overview and Chrome extension](PRIVACY-WALLET.md)
- [Wallet user guide](https://quantumsshield.com/wallet/docs/)
- [Wallet privacy policy](https://quantumsshield.com/wallet/preview/privacy.html)
- Product support: **admin@quantumsshield.com**
- [White paper](WHITEPAPER.md)
- [Product roadmap](ROADMAP.md)
- [Public API guide](API-GUIDE.md)
- [Download white paper PDF](https://quantumsshield.com/downloads/quantum-shield-whitepaper-v1.pdf)
- [Public API schema](https://quantumsshield.com/openapi.json)

## QUS and planned payments

QUS is the planned service-payment token, with a planned total supply of **1,000,000,000 QUS**. QUS payments and x402 micropayments for agents are future integrations, not active beta features. No token contract or launch is announced here. This repository does not specify allocations or tokenomics.

## What this repository contains

This is Quantum Shield's public documentation and brand repository. It is not the deployable application source. The wallet extension implementation and packaged builds are not published in this repository. Backend implementation, detection logic, private administration, infrastructure configuration, and credentials are intentionally excluded. The live service is available at [quantumsshield.com](https://quantumsshield.com/).

## Feedback

For ordinary product feedback, describe the page, steps, and expected result. Never include seed phrases, private keys, passwords, API keys, personal information, or confidential security findings in public issues.

## Public code example

[Read-only wallet API example](example-wallet.mjs) demonstrates using the public service with Node.js 22 or newer. No keys or wallet signatures are needed. It is not the backend source.

## Official community

[Website](https://quantumsshield.com/) · [X](https://x.com/quantumsshield) · [Telegram Chat](https://t.me/QuntumsShield) · [Telegram Channel](https://t.me/QuntumShield)

Use these official channels for product updates. No token contract is announced in this repository.
