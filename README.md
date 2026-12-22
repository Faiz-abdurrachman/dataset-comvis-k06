# Brief — Trustless Freelance Escrow on Monad

**Brief** is a decentralized freelance marketplace where payments are locked in a smart contract escrow and released only when work is approved — no middlemen, no chargebacks, no trust required.

Built on **Monad Testnet** with AI-powered dispute resolution via Google Gemini.

---

## The Problem

Traditional freelance platforms (Upwork, Fiverr) hold your money and act as judge when things go wrong. They charge 20% fees, can freeze accounts arbitrarily, and take days to resolve disputes. Both clients and freelancers are at their mercy.

## The Solution

Brief locks payment in a smart contract the moment a job is posted. The contract releases funds automatically — to the freelancer when work is approved, or back to the client if work never comes. When there's a genuine dispute, an AI oracle evaluates both sides and calls the contract directly on-chain. No human arbitrator. No platform taking a cut.

---

## Live Demo

| | |
|---|---|
| **Network** | Monad Testnet (Chain ID: 10143) |
| **Contract** | `0x852C1aC9C68Df4BBf0133dd859ec866b1E69BA90` |
| **RPC** | `https://testnet-rpc.monad.xyz` |
| **Explorer** | `https://testnet.monadexplorer.com` |

> Get testnet MON from the Monad faucet to use the app.

---

## How It Works

### User Flow

```
Client                          Contract                        Freelancer
  │                                 │                                │
  ├─── createJob(budget, desc) ────►│ (funds locked in escrow)       │
  │                                 │◄────────── acceptJob(id) ──────┤
  │                                 │                                │
  │                          [work happens]                          │
  │                                 │                                │
  │                                 │◄────── submitWork(id, proof) ──┤
  │◄─────────────────── notified ───┤                                │
  │                                 │                                │
  ├─── approveWork(id) ────────────►│──── pay freelancer ───────────►│
  │    (or triggerDispute)          │                                │
  │                                 │                                │
  │           [if disputed]         │                                │
  │                                 │                                │
  │    AI Oracle evaluates both sides and calls resolveDispute()     │
  │                                 │                                │
  │                         winner gets paid                         │
```

### Job Status Lifecycle

```
OPEN → ACTIVE → SUBMITTED → COMPLETED
                          ↘ DISPUTED → COMPLETED (AI resolves)
         (timeout) ↘ REFUNDED
```

| Status | Meaning |
|---|---|
| `OPEN` | Job posted, funds locked, waiting for freelancer |
| `ACTIVE` | Freelancer accepted, work in progress |
| `SUBMITTED` | Freelancer submitted work, awaiting client review |
| `COMPLETED` | Work approved, freelancer paid |
| `DISPUTED` | Client triggered dispute, AI oracle resolving |
| `REFUNDED` | Client reclaimed funds (freelancer didn't accept in time) |

---

## Smart Contract

**Contract:** `FairWorkEscrow.sol`  
**Deployed:** `0x852C1aC9C68Df4BBf0133dd859ec866b1E69BA90` on Monad Testnet  
**Language:** Solidity ^0.8.28  
**Toolchain:** Foundry

### Core Functions

| Function | Who Calls | What It Does |
|---|---|---|
| `createJob(description)` | Client | Posts a job, locks ETH/MON as escrow |
| `acceptJob(jobId)` | Freelancer | Accepts and starts the job |
| `submitWork(jobId, workProof)` | Freelancer | Submits deliverables (URL/IPFS link) |
| `approveWork(jobId)` | Client | Releases escrowed funds to freelancer |
| `triggerDispute(jobId)` | Client | Escalates to AI oracle |
| `resolveDispute(jobId, outcome)` | Oracle wallet | Calls outcome on-chain after AI verdict |
| `claimRefund(jobId)` | Client | Reclaims funds if freelancer didn't accept |
| `getJob(jobId)` | Anyone | Read full job struct |
| `getJobsByStatus(status)` | Anyone | List jobs by status |

### Dispute Outcomes

| Outcome | Result |
|---|---|
| `CLIENT_WINS` | Funds returned to client |
| `FREELANCER_WINS` | Funds released to freelancer |
| `SPLIT` | 50/50 split |

### On-Chain Verdict Proof

When a dispute is resolved, the AI's verdict string is stored directly in the contract event:

```
DisputeResolved(jobId, outcome, verdict)
```

The full reasoning (which submission was evaluated, what criteria were used, why one party won) is permanently on-chain. Anyone can verify it via the explorer.

### Design Decisions

- **`disputeTimeout = 30s`** — set short for demo purposes; production would use 7 days
- **Oracle pattern** — AI can't call contracts directly; a backend wallet holds the oracle private key and submits the on-chain tx after Gemini returns a verdict
- **Structured description** — contract only stores a single `string description`; all job metadata (title, category, skills, deliverables, deadline, revisions) is serialized into a structured plain-text format and parsed by the frontend

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Blockchain** | Monad Testnet |
| **Smart Contracts** | Solidity 0.8.28, Foundry |
| **Frontend** | Next.js 16 (App Router) |
| **Web3** | wagmi v2 + viem + RainbowKit |
| **AI** | Google Gemini 1.5 Flash |
| **Styling** | Tailwind CSS |
| **Language** | TypeScript |

---

## Project Structure

```
/
├── app/
│   ├── page.tsx              # Landing page
│   ├── create/page.tsx       # Post a new job (escrow creation)
│   ├── jobs/page.tsx         # Browse open jobs
│   ├── job/[id]/page.tsx     # Job detail + workflow actions
│   ├── api/
│   │   ├── generate-job/     # Gemini: AI-assisted job description
│   │   └── resolve-dispute/  # Oracle: AI verdict → on-chain call
│   └── layout.tsx
├── lib/
│   ├── contract.ts           # ABI, contract address, JobStatus enum
│   ├── parseJob.ts           # serializeJob() / parseJob() for on-chain format
│   ├── ai.ts                 # Gemini API wrapper
│   └── wagmi.ts              # wagmi + RainbowKit config
├── components/
│   └── ClientRoot.tsx        # Dynamic-loaded wrapper (prevents RainbowKit SSR crash)
├── monad/brief/contracts/
│   ├── src/FairWorkEscrow.sol
│   └── script/Deploy.s.sol
└── .env.local
```

---

## Running Locally

### Prerequisites

- Node.js 18+
- A wallet with Monad Testnet MON (get from faucet)
- Google Gemini API key (free tier works)
- WalletConnect Project ID (free at cloud.walletconnect.com)

### Setup

```bash
# 1. Clone
git clone <repo-url>
cd <repo>

# 2. Install dependencies
npm install

# 3. Configure environment
cp .env.local.example .env.local
# Fill in the values (see below)

# 4. Run dev server
npm run dev
```

Open `http://localhost:3000`

### Environment Variables

```bash
# .env.local

# AI — for job generation and dispute resolution
GEMINI_API_KEY=your_gemini_api_key

# Oracle — wallet that calls resolveDispute() on-chain
# NEVER use a wallet with real funds here
ORACLE_PRIVATE_KEY=0x...

# Contract deployed on Monad Testnet
NEXT_PUBLIC_CONTRACT_ADDRESS=0x852C1aC9C68Df4BBf0133dd859ec866b1E69BA90

# WalletConnect (get free at cloud.walletconnect.com)
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=your_project_id
```

### Add Monad Testnet to MetaMask

| Field | Value |
|---|---|
| Network Name | Monad Testnet |
| RPC URL | `https://testnet-rpc.monad.xyz` |
| Chain ID | `10143` |
| Currency Symbol | `MON` |
| Block Explorer | `https://testnet.monadexplorer.com` |

---

## End-to-End Demo

You'll need two wallets — one as Client, one as Freelancer.

### Happy Path (Work Approved)

1. **Client:** Connect wallet → "Post a Job"
2. Fill in title, category, description, skills, deliverables, budget (e.g. 0.01 MON), deadline
3. Optionally use the "Generate with AI" button — describe your project in plain English
4. Click **"Post Job & Lock X MON"** → confirm in MetaMask
5. Funds are now locked in the contract
6. **Freelancer:** Go to Browse Jobs → find the job → click "View & Accept"
7. Click **"Accept Job"** → confirm in MetaMask
8. Do the work, then click **"Submit Work"** → paste a link to deliverables → confirm
9. **Client:** See the submitted work → click **"Approve Work"** → confirm
10. Freelancer receives the MON automatically

### Dispute Path (AI Oracle Decides)

1. Follow steps 1–8 above (freelancer submits work)
2. **Client:** Instead of approving, click **"Trigger Dispute"**
3. The AI oracle (Gemini) receives: job description, deliverables, submitted work link
4. Gemini returns a verdict: `CLIENT_WINS`, `FREELANCER_WINS`, or `SPLIT`
5. The oracle wallet calls `resolveDispute()` on-chain
6. Funds are distributed according to the verdict
7. The full reasoning is stored in the `DisputeResolved` event on-chain

### Refund Path (Freelancer Never Shows)

1. Client posts a job (funds locked)
2. No freelancer accepts within the timeout window
3. Client clicks **"Claim Refund"** → funds returned

---

## Deploying the Contract

```bash
cd monad/brief/contracts

# Install Foundry if needed
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Deploy using the Node.js script (more reliable than forge on Monad)
node deploy-contract.mjs
```

The deploy script uses viem directly (same HTTP stack as the browser) to avoid RPC issues that affect forge/cast on some networks.

---

## Limitations & Roadmap

### Current Limitations (Testnet Demo)
- `disputeTimeout = 30 seconds` — intentionally short for demos
- Single oracle wallet — centralized trust point for dispute resolution
- No reputation system — any wallet can post/accept jobs
- No categories/search on-chain — metadata is frontend-parsed only
- Work proof is just a string (URL) — no IPFS integration yet

### Roadmap
- [ ] Decentralized oracle network (multiple signers)
- [ ] IPFS for work submission and job attachments
- [ ] On-chain reputation scores (ERC-721 based)
- [ ] Milestone-based escrow (release funds in stages)
- [ ] Staking for freelancers (skin in the game)
- [ ] Mainnet deployment

---

## Why Monad?

Monad's EVM-compatible parallel execution means:
- **Low latency** — contract calls confirm fast, making the escrow UX feel snappy
- **Low fees** — clients can post small jobs without gas eating the budget
- **Full EVM compatibility** — deploy standard Solidity, use standard tools (Foundry, wagmi, viem)

Brief is a Web3 marketplace/consumer dApp. It uses the blockchain for what blockchains are actually good at: trustless value transfer, immutable state, and verifiable on-chain events — not as a buzzword.

---

## License

MIT
# dataset-comvis-k06
