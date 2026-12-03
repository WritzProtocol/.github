<p align="center">
  <a href="https://writz.xyz">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WritzProtocol/writz/main/docs/brand/writz-lockup-white.svg">
      <img alt="Writz" src="https://raw.githubusercontent.com/WritzProtocol/writz/main/docs/brand/writz-lockup-black.svg" width="280">
    </picture>
  </a>
</p>

<h3 align="center">Bitcoin was built to be yours. Your loans should be too.</h3>

<p align="center">
  Borrow dollars against native BTC, without a custodian holding it and without wrapping it.
</p>

<p align="center">
  <a href="https://github.com/WritzProtocol/writz/actions/workflows/ci.yml?query=branch%3Amain"><img alt="CI" src="https://github.com/WritzProtocol/writz/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://stellar.expert/explorer/testnet/contract/CBI4AGULYDCCNYHKAC5HBCIF7X3YEZCYFXLYVLQWUOKPLXWO7LJCKG4Q"><img alt="Network: Stellar testnet" src="https://img.shields.io/badge/network-Stellar%20testnet-blue"></a>
  <a href="https://www.npmjs.com/package/@writz/sdk"><img alt="npm: @writz/sdk" src="https://img.shields.io/npm/v/@writz/sdk?label=%40writz%2Fsdk"></a>
  <a href="https://crates.io/crates/writz-spv-client"><img alt="crates.io: writz-spv-client" src="https://img.shields.io/crates/v/writz-spv-client?label=writz-spv-client"></a>
  <a href="https://github.com/WritzProtocol/writz/blob/main/LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/license-Apache%202.0-blue"></a>
</p>

<p align="center">
  <a href="https://testnet.writz.xyz"><b>Testnet app</b></a> &nbsp;·&nbsp;
  <a href="https://docs.writz.xyz"><b>Documentation</b></a> &nbsp;·&nbsp;
  <a href="https://writz.xyz">Website</a> &nbsp;·&nbsp;
  <a href="https://doi.org/10.5281/zenodo.23148520">Whitepaper</a> &nbsp;·&nbsp;
  <a href="https://x.com/WritzProtocol">X</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/company/writz-protocol/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://discord.gg/zDa4xRN9Xe">Discord</a>
</p>

---

Writz is a lending protocol on Stellar backed by native BTC. A Bitcoin Script holds the collateral on Bitcoin itself, so no company can move it, freeze it, or lose it, and it never becomes a wrapped token. A relayer proves the deposit to Soroban with an SPV proof, and a Bitcoin light client contract verifies that proof on chain. Borrowers draw USDC against their Bitcoin and repay on their own schedule. Lenders earn from that borrowing demand, and the protocol keeps 15% of the interest. Every position is public on chain. Live on Stellar testnet.

> [!IMPORTANT]
> **Testnet only.** Writz runs on Stellar testnet with Bitcoin Signet coins. It has not been externally audited, and no Writz contract is deployed on Stellar mainnet. Mainnet is planned for Q2 to Q3 2027. Do not send real funds.

## How a loan works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WritzProtocol/writz/main/docs/diagrams/full-picture-dark.svg">
  <img alt="The five steps of a Writz loan: lock BTC on Bitcoin, prove the lock with bitcoin-spv, borrow USDC from writz-lend, repay, and release the BTC, with a timelock exit if Writz stops" src="https://raw.githubusercontent.com/WritzProtocol/writz/main/docs/diagrams/full-picture.svg">
</picture>

1. **Lock.** The borrower sends native BTC to a vault address derived for this deposit: a Bitcoin Script, not an account anyone controls.
2. **Prove.** After the required confirmations, the relayer assembles a proof (raw transaction, headers, Merkle path) and `bitcoin-spv` checks it on Soroban against its stored Bitcoin header chain.
3. **Borrow.** `writz-lend` records the position and lends USDC from its pool, keeping the collateral ratio at 150% or more.
4. **Repay.** The borrower repays USDC plus interest, partly or in full, on their own schedule.
5. **Release.** Once the loan is fully repaid, Writz co-signs the release and the borrower countersigns and broadcasts it on Bitcoin.

If Writz ever stops responding, the borrower takes the BTC back alone once the timelock chosen at deposit has passed.

## Why it is different

| | Writz | Custodial lenders and wrapped BTC |
|---|---|---|
| **Who holds the BTC** | A Bitcoin Script. Neither Writz nor the borrower can move it alone before the timelock | A custodian or a signer set |
| **What the collateral is** | Native BTC on the Bitcoin chain | A wrapped token |
| **How the deposit is proven** | A Bitcoin light client on Soroban checks proof-of-work and Merkle inclusion | The issuer or bridge attests to it |
| **If the protocol disappears** | The borrower reclaims the BTC alone after the timelock | Depends on the custodian staying available |

Writz removes the custodian, not every assumption. Today a single protocol key co-signs releases, so a borrower who is refused waits for the timelock, and the relayer is the only header source on Signet. What each party can and cannot do is set out in [What you trust today](https://github.com/WritzProtocol/writz#what-you-trust-today) and the [security model](https://docs.writz.xyz/security/security-model).

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WritzProtocol/writz/main/docs/diagrams/system-architecture-dark.svg">
  <img alt="Writz system architecture: borrower and lender, the Writz vault on Bitcoin, writz-lend and bitcoin-spv on Soroban, price oracles, and the off-chain keepers, protocol signers and relayer" src="https://raw.githubusercontent.com/WritzProtocol/writz/main/docs/diagrams/system-architecture.svg">
</picture>

Bitcoin is the custody layer and Stellar is the execution layer. Stellar runs the loan because Circle issues USDC natively there, and Soroban's compute budget fits a full Bitcoin header light client written in Rust.

| Component | Role |
|---|---|
| **`bitcoin-spv`** | Soroban contract. A Bitcoin light client: stores headers anchored to a public checkpoint and verifies that a transaction is confirmed, with no oracle, bridge or federation |
| **`writz-lend`** | Soroban contract. Registers deposits, prices them against BTC/USD, and issues, accrues, liquidates and settles USDC loans |
| **Relayer** | Watches Bitcoin, submits headers, builds proofs, and co-signs the release once a loan is repaid |
| **Bitcoin Script vault** | P2WSH script with a cooperative path and a timelock path the borrower can use alone |

The diagrams show the protocol as designed. The 2-of-3 signer set, the second price source and settlement on Bitcoin are planned before mainnet and are not on testnet yet; the [technical architecture](https://docs.writz.xyz/architecture/technical-overview) separates what is live from what is designed.

### The vault

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WritzProtocol/writz/main/docs/diagrams/vault-spending-paths-dark.svg">
  <img alt="The two spending paths of the Writz vault: a cooperative path for release or liquidation, and a timelock path the borrower can use alone after height H" src="https://raw.githubusercontent.com/WritzProtocol/writz/main/docs/diagrams/vault-spending-paths.svg">
</picture>

## Status

| What | Status |
|---|---|
| Bitcoin SPV verification on Soroban | Live on testnet |
| Deposit, borrow, repay and release | Live on testnet |
| P2WSH locking and co-signed BTC release | Broadcast on Bitcoin Signet |
| USDC lenders earn the interest borrowers pay | Live on testnet |
| Receive the loan as EURC or PYUSD (Soroswap) or as USDC on Base Sepolia (Circle CCTP V2) | Live on testnet |
| External audit, 2-of-3 signers, Stellar mainnet | Planned, mainnet Q2 to Q3 2027 |

Live contract addresses, deployment history and verified calls are in [`contracts/deployments/testnet.md`](https://github.com/WritzProtocol/writz/blob/main/contracts/deployments/testnet.md).

## Build on Writz

The Bitcoin SPV light client is open infrastructure. Any Stellar contract or app can check that a Bitcoin Signet transaction is confirmed with one call to `bitcoin-spv`, at no fee.

```bash
cargo add writz-spv-client   # Rust, from a Soroban contract
npm install @writz/sdk       # TypeScript, from an app
```

Start with [Build on Writz](https://docs.writz.xyz/developers/integrate), the [SPV SDK](https://docs.writz.xyz/developers/spv-sdk) reference and the runnable [`examples/`](https://github.com/WritzProtocol/writz/tree/main/examples). Coding agents can read [`AGENTS.md`](https://github.com/WritzProtocol/writz/blob/main/AGENTS.md) and [`llms.txt`](https://docs.writz.xyz/llms.txt).

## Repositories

| Repository | What it holds |
|---|---|
| [**writz**](https://github.com/WritzProtocol/writz) | The protocol: Soroban contracts, Bitcoin Script tooling, relayer, watchtower, SDK, frontend and documentation |
| [**usdt0-stellar-testnet**](https://github.com/WritzProtocol/usdt0-stellar-testnet) | A testnet stand-in token between Stellar testnet and Arbitrum Sepolia, used for development. It is not USDT0 |

## Recognition

- 1st Place, Pulso hackathon, Colombia edition
- Two Instawards from the Stellar ecosystem

## Team

Writz is built by four cofounders.

| | Role | GitHub |
|---|---|---|
| **Miguel Nieto** | Co-founder, Product Lead | [@miguelnietoa](https://github.com/miguelnietoa) |
| **Sebastián Salazar** | Co-founder, Protocol Engineering Lead | [@salazarsebas](https://github.com/salazarsebas) |
| **Kevin Membreño** | Co-founder, Frontend Lead | [@KevinMB0220](https://github.com/KevinMB0220) |
| **Josue Araya** | Co-founder, Infrastructure Lead | [@Josue19-08](https://github.com/Josue19-08) |

## Contributing and security

Issues and pull requests are welcome in [writz](https://github.com/WritzProtocol/writz); read [CONTRIBUTING.md](https://github.com/WritzProtocol/writz/blob/main/CONTRIBUTING.md) first. Report vulnerabilities privately as described in [SECURITY.md](https://github.com/WritzProtocol/writz/blob/main/SECURITY.md), not in a public issue. Everything else: contact@writz.xyz.

---

<sub>Writz is open source under Apache 2.0. It is independent software, not affiliated with or endorsed by the Stellar Development Foundation.</sub>
