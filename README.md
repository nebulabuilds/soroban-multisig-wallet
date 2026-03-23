# 🔐 soroban-multisig-wallet

> A production-grade M-of-N multi-signature wallet built on Soroban, with a React dashboard for proposal management and signer coordination on the Stellar network.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Built with Soroban](https://img.shields.io/badge/built%20with-Soroban-blueviolet)
![Drips Wave Program](https://img.shields.io/badge/Drips-Wave%20Program-8B5CF6)

---

## 🧩 What Is This?

`soroban-multisig-wallet` brings robust multi-signature security to the Soroban ecosystem. Teams, DAOs, and protocol treasuries can deploy a shared wallet where a configurable number of signers (e.g., 3-of-5) must approve any outgoing transaction before it executes.

It ships both the **Soroban smart contract** and a **React management dashboard**, making it a complete end-to-end solution.

Key features:
- **Configurable thresholds** — set any M-of-N approval requirement at deploy time or update post-deployment
- **Proposal lifecycle** — create, approve, reject, and execute proposals on-chain
- **Expiry windows** — proposals auto-expire after a configurable ledger count
- **Signer management** — add or remove signers via a governance proposal

---

## 🏗️ Technical Architecture

### Smart Contract Layer
- **Rust + Soroban SDK** — core multisig logic with `propose`, `approve`, `reject`, `execute`, `add_signer`, `remove_signer` entry points
- **On-chain storage** — signer registry, proposal map (with XDR-encoded calldata), vote tallies, and expiry ledgers stored in Soroban's persistent storage
- **Reentrancy-safe** — execution flag pattern prevents recursive calls during proposal execution

### Frontend Layer
- **Next.js 14 (App Router)** — file-based routing with server components for proposal list hydration
- **Tailwind CSS** — responsive dashboard layout with dark mode support
- **Freighter API + Stellar Wallets Kit** — transaction signing for each approval step
- **`@stellar/stellar-sdk`** — contract invocation and XDR decoding for proposal calldata display

### Scripts & Tooling
- **Node.js scripts** — `deploy-multisig.js`, `propose-tx.js`, `approve-proposal.js`, `execute-proposal.js`
- **Makefile** — `make build`, `make test`, `make deploy-testnet` shortcuts
- **Soroban CLI** — contract compilation and testnet deployment

---

## 🌊 Drips Wave Program

This repository is an **active participant in the [Drips Wave Program](https://www.drips.network/)** — a protocol that funds open-source contributors by streaming payments for solving scoped GitHub issues.

### How to Contribute & Earn Rewards

**Step 1 — Register on Drips**
1. Visit [drips.network](https://www.drips.network/) and connect your Ethereum-compatible wallet
2. Search for `nebulabuilds/soroban-multisig-wallet` under **Projects**
3. Follow the project to track newly funded issues

**Step 2 — Browse Funded Issues**

| Label | Complexity | Scope Examples |
|-------|-----------|----------------|
| `drips:trivial` | Small fixes | Fix UI alignment on ProposalCard, add missing test for expiry logic |
| `drips:medium` | Feature work | Add CSV export of proposal history, implement signer ENS-style label support |
| `drips:high` | Core changes | Build batch proposal execution, add time-lock delay feature to contract |

**Step 3 — Claim an Issue**
1. Browse [open issues](../../issues) tagged `drips:*`
2. Comment **"I'd like to claim this"** and await maintainer assignment (24–48 hrs)
3. Branch naming: `feat/issue-{number}-short-description`

**Step 4 — Submit & Earn**
1. Open a Pull Request referencing the issue (`Closes #XX`)
2. Ensure `make test` passes for contract tests and `npm test` for frontend
3. After merge, Drips streams the reward directly to your wallet 🎉

> 💡 First time here? Grab a `good first issue` + `drips:trivial` combo to get warmed up!

---

## 📁 Project Structure
```
soroban-multisig-wallet/
├── contracts/
│   └── multisig/
│       ├── src/              # lib.rs, proposals.rs, signers.rs, execute.rs
│       └── Cargo.toml
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ProposalCard/     # Displays proposal status, votes, and actions
│   │   │   ├── SignerList/       # Lists current signers with add/remove controls
│   │   │   ├── ThresholdConfig/  # UI for updating M-of-N threshold
│   │   │   └── TxQueue/          # Pending proposals awaiting execution
│   │   ├── hooks/                # useMultisig, useProposals, useSigners
│   │   └── pages/                # Dashboard, Proposal Detail, Settings
│   └── public/
├── scripts/                      # deploy-multisig.js, propose-tx.js, approve-proposal.js
├── tests/
│   ├── contract/                 # Rust integration tests for all contract entry points
│   └── frontend/                 # Vitest + React Testing Library
├── Makefile
└── README.md
```

---

## 🚀 Quick Start
```bash
# 1. Build and test the contract
make build && make test

# 2. Deploy to Stellar testnet
make deploy-testnet

# 3. Start the dashboard
cd frontend && npm install && npm run dev
```

---

## 📄 License

MIT © [NebulaBuild Protocol](https://github.com/nebulabuilds)
