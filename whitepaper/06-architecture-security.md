# 6. Architecture & Security

> RiskGuard is read-only by design. It never takes custody of funds and never requests permission to move them.

RiskGuard's relationship with a user's wallet is strictly observational. The application reads on-chain state to detect and score positions. It does not request token approvals, it does not initiate transactions, and it never holds user funds. Authentication is performed through message signing — Sign-In with Ethereum for EVM wallets and Ed25519 signature verification for Solana wallets — which proves wallet ownership without granting any spending permission.

## Technical stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind |
| EVM wallets | wagmi + viem + RainbowKit |
| Solana wallets | Solana Wallet Adapter (Wallet Standard) |
| Backend | Node.js + Express + TypeScript |
| Data | PostgreSQL + Redis |
| RPC & data providers | Helius (Solana), Alchemy (EVM), DeFiLlama, security-data APIs |
| Notifications | Email (Resend) + Telegram |

## Reliability engineering

Reading live blockchain state reliably at scale requires careful engineering. RiskGuard incorporates several reliability mechanisms developed in response to real-world failure modes:

* **Request coalescing** — concurrent requests for the same wallet are merged into a single in-flight computation, preventing redundant load and race conditions.
* **Non-decreasing confirmed cache** — a detection result is only allowed to replace a prior result if it accounts for at least as many positions, preventing transient RPC failures from causing positions to flicker out of view.
* **Automatic retry with backoff** — flaky RPC calls are retried with exponential backoff before falling back to the last known good result.
* **Transaction-history fallbacks** — where direct enumeration is limited by RPC providers, historical transaction analysis is used to recover positions.

{% hint style="success" %}
**Security posture.** The combination of read-only access, signature-based authentication, and no custody of funds means that connecting to RiskGuard carries none of the smart-contract risk associated with granting token approvals. The worst-case data exposure is the public, on-chain contents of a wallet the user has chosen to connect.
{% endhint %}
