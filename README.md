<div align="center">

# AgroChain

**Direct Farmer-to-Trader Agricultural Commerce on the Shardeum Blockchain**

An open-source agricultural trading platform connecting farmers, traders, transporters, and Farmer Producer Organizations (FPOs) with transparent trade agreements, delivery tracking, UPI payment verification, and live market intelligence.

[![Built on Shardeum](https://img.shields.io/badge/Shardeum-Mezame_Testnet-00D4AA?style=for-the-badge&labelColor=1a1a1a)](https://shardeum.org)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.28-363636?style=for-the-badge&logo=solidity&logoColor=white)](https://soliditylang.org)
[![Turborepo](https://img.shields.io/badge/Turborepo-Monorepo-EF4444?style=for-the-badge&logo=turborepo&logoColor=white)](https://turbo.build)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge&labelColor=1a1a1a)](#license)

[Web Application](https://agro-chain-web.vercel.app) | [Smart Contract Explorer](https://explorer-mezame.shardeum.org/account/0x62101bd18f7466E86D8792b16aEE50ed027fD5D1) | [Mandi Intelligence Docs](docs/technical/mandi-intelligence.md)

</div>

---

## Problem Statement

Traditional agricultural supply chains rely heavily on multi-layered intermediaries, creating structural inefficiencies for both producers and buyers:

- **Intermediary Dependence:** Farmers frequently sell through multiple middlemen, reducing farm-gate margins and obscuring final market pricing.
- **Opaque Trade Agreements:** Verbal or paper-based agreements leave terms, quantities, and agreed prices difficult to enforce or audit.
- **Payment Uncertainty:** Farmers lack reliable confirmation of when or whether buyers have initiated settlement after produce leaves the farm.
- **Limited Delivery Visibility:** Once produce is dispatched, neither farmers nor traders have a shared, tamper-evident record of pickup and delivery milestones.
- **Record Verification Gaps:** Resolving disputes over grades, weights, or payments is slow when transaction histories live in disconnected ledgers.

---

## Our Solution

AgroChain pairs familiar web workflows and UPI payments with an on-chain state machine on the **Shardeum Mezame Testnet**:

- **Direct Farmer-to-Trader Marketplace:** Farmers list produce directly or respond to open trader crop requirements, while FPOs can aggregate member procurement into standardized lots.
- **Gasless Blockchain Relay:** Users do not need to manage seed phrases or hold native tokens. The backend provisions an encrypted wallet on signup and submits on-chain transactions through a funded relay service.
- **Enforced Trade Lifecycle:** The `TradeAgreement.sol` smart contract enforces sequential state transitions (`CREATED` -> `AGREED` -> `IN_DELIVERY` -> `DELIVERED` -> `COMPLETED`).
- **Cryptographic Payment Proof:** Razorpay UPI settlements are verified via webhook, hashed with SHA-256 (`utrHash`), and anchored on-chain before a trade can be marked `COMPLETED`.
- **Verifiable History:** Every trade exposes its on-chain ID and transaction hash for independent verification on the Shardeum Explorer.

---

## Key Features

| Capability | Implementation Details |
| :--- | :--- |
| **Role-Based Platform** | Supports `farmer`, `trader`, `transporter`, and `fpo` accounts with JWT and OTP authentication. |
| **Invisible Wallets** | Automatically generates an Ethereum-compatible keypair per user and stores the private key encrypted with AES-256-CBC in MongoDB (`WalletKey`). |
| **Gasless Relay Service** | `blockchainRelay.js` executes contract calls on Shardeum Mezame Testnet so end users never pay gas fees. |
| **Smart Contract Agreements** | `TradeAgreement.sol` manages both direct trades (`createTrade`, `agreeTrade`, `markPickedUp`, `markDelivered`, `addPaymentProof`, `completeTrade`) and reverse `CropRequest` flows. |
| **UPI Payment Verification** | Integrates Razorpay orders and webhooks; extracts the UPI UTR, hashes it with SHA-256, and writes the proof on-chain. |
| **Delivery Bundling** | Groups compatible trades sharing origin/destination cities within a 2-day delivery window (`@agrochain/store` bundler and `/api/bundle`). |
| **QR Trade Verification** | Generates trade QR codes (`QRDisplay`, `qrcode.react`) and supports scanning (`html5-qrcode`) to inspect trade status. |
| **Mandi Intelligence** | Fetches and analyzes Agmarknet mandi price data from `data.gov.in` with price trends, forecasts, sell signals, and regional comparisons. |
| **Shared Monorepo Packages** | Cross-platform TypeScript packages (`@agrochain/api`, `@agrochain/store`, `@agrochain/ui`, `@agrochain/blockchain`) shared across workspaces. |

---

## Product Screenshots

### Farmer Experience

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/farmer-dashboard.png" alt="Farmer Dashboard" width="100%" />
      <br />
      <sub><strong>Farmer Dashboard:</strong> Active trades, listing shortcuts, and recent deal statuses.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/sell-crop-modal.png" alt="Sell Crop Intro Modal" width="100%" />
      <br />
      <sub><strong>Guided Listing Flow:</strong> Step-by-step crop listing overview for farmers.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/add-produce-step1.png" alt="Step 1 Select Crop" width="100%" />
      <br />
      <sub><strong>Crop Selection:</strong> Visual crop catalog with custom crop input support.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/confirm-listing.png" alt="Confirm Listing" width="100%" />
      <br />
      <sub><strong>Listing Confirmation:</strong> Review crop type, quantity, grade, and estimated value before publishing.</sub>
    </td>
  </tr>
</table>

### Trader Experience

<table>
  <tr>
    <td width="33%" align="center">
      <img src="assets/screenshots/trader-login.png" alt="Trader Login" width="100%" />
      <br />
      <sub><strong>Trader Portal Login:</strong> Authenticated access for verified buyers.</sub>
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/farmer-marketplace.png" alt="Farmer Marketplace" width="100%" />
      <br />
      <sub><strong>Produce Marketplace:</strong> Browse farmer listings by crop category, grade, and price.</sub>
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/post-requirement.png" alt="Post Crop Requirement" width="100%" />
      <br />
      <sub><strong>Post Requirement:</strong> Publish open crop procurement requests for farmers to accept.</sub>
    </td>
  </tr>
</table>

### Trade Management & Verification

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/trader-orders.png" alt="Trader Orders and History" width="100%" />
      <br />
      <sub><strong>Order Tracking:</strong> Filterable trade history with step-by-step fulfillment progress.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/trade-timeline.png" alt="Trade Timeline Drawer" width="100%" />
      <br />
      <sub><strong>Trade Timeline:</strong> Detailed milestone drawer tracking contract execution and delivery.</sub>
    </td>
  </tr>
</table>

---

## How AgroChain Works

The following sequence distinguishes off-chain application operations (MongoDB persistence, JWT APIs, and Razorpay webhooks) from on-chain transactions relayed to `TradeAgreement.sol` on Shardeum:

```mermaid
sequenceDiagram
    autonumber
    actor Farmer
    actor Trader
    actor Transporter
    participant App as Web / API Backend
    participant DB as MongoDB
    participant Pay as Razorpay UPI
    participant Chain as TradeAgreement.sol (Shardeum)

    Farmer->>App: Publish crop listing (off-chain)
    App->>DB: Save Listing & photo upload

    Farmer->>App: Initiate trade with Trader
    App->>DB: Persist Trade record
    App->>Chain: relayCreateTrade() [On-Chain: CREATED]
    Chain-->>App: Emit TradeCreated(id, farmer, trader, cropName)

    Trader->>App: Agree to trade terms
    App->>Chain: relayAgreeTrade() [On-Chain: AGREED]
    Chain-->>App: Emit StateUpdated(id, AGREED)

    Trader->>App: Assign Transporter
    App->>DB: Update transporter & delivery bundle check
    App->>Chain: relayAssignTransporter() [On-Chain]

    Transporter->>App: Confirm pickup
    App->>Chain: relayMarkPickedUp() [On-Chain: IN_DELIVERY]

    Transporter->>App: Confirm delivery
    App->>Chain: relayMarkDelivered() [On-Chain: DELIVERED]

    Trader->>Pay: Complete UPI payment via Razorpay
    Pay-->>App: POST /api/payment/webhook (payment.captured)
    App->>App: Compute SHA-256 hash of UTR
    App->>Chain: relayAddPaymentProof(utrHash) [On-Chain]
    Chain-->>App: Emit PaymentProofAdded(id, utrHash)

    Farmer->>App: Confirm settlement & complete trade
    App->>Chain: relayCompleteTrade() [On-Chain: COMPLETED]
    Chain-->>App: Emit StateUpdated(id, COMPLETED)
```

---

## System Architecture

```mermaid
flowchart TB
    subgraph Clients["Client Applications"]
        Web["Next.js 15 Web App\n(apps/web)"]
        Mobile["Expo React Native App\n(apps/mobile - Scaffold)"]
    end

    subgraph Shared["Shared Workspace Packages"]
        API["@agrochain/api\nAxios Client & Typed Endpoints"]
        Store["@agrochain/store\nZustand State & Delivery Bundler"]
        UI["@agrochain/ui\nTradeCard, Timeline, QRDisplay"]
        BC["@agrochain/blockchain\nEthers.js Read-Only Contract Reader"]
    end

    subgraph Backend["Node.js / Express Backend (backend/)"]
        Routes["REST API Routes\nauth, trade, listing, request,\nbundle, payment, fpo, mandi-intelligence"]
        Wallet["Wallet Manager\nAES-256-CBC Key Encryption"]
        Relay["Blockchain Relay\nGasless Tx Submission"]
        Mandi["Mandi Intelligence Service\nAnalytics, Caching & Normalizer"]
    end

    subgraph External["Data, Payments & Blockchain"]
        Mongo[("MongoDB\nUsers, Trades, Listings,\nWalletKeys, MandiPrices")]
        Razorpay["Razorpay API\nUPI Orders & Webhooks"]
        GovAPI["data.gov.in\nAgmarknet Mandi Prices"]
        Shardeum["Shardeum Mezame Testnet\nTradeAgreement.sol"]
    end

    Web --> API
    Web --> Store
    Web --> UI
    Web --> BC
    Mobile --> API
    Mobile --> Store
    Mobile --> UI

    API -->|HTTP / JWT| Routes
    BC -->|JSON-RPC Read| Shardeum

    Routes --> Mongo
    Routes --> Wallet
    Wallet --> Mongo
    Routes --> Relay
    Routes --> Razorpay
    Routes --> Mandi
    Mandi --> GovAPI
    Mandi --> Mongo
    Relay -->|Signed Relay Tx| Shardeum
```

---

## Blockchain Architecture

### Network & Deployment

- **Network:** Shardeum Mezame Testnet (Testnet environment; not mainnet)
- **RPC Endpoint:** `https://api-mezame.shardeum.org`
- **Chain ID:** `8119` (configured in `contracts/hardhat.config.js` and enforced in `backend/src/services/blockchainRelay.js`)
- **Contract Address:** `0x62101bd18f7466E86D8792b16aEE50ed027fD5D1` (recorded in [`contracts/deployed.json`](contracts/deployed.json))
- **Explorer:** [View Contract on Shardeum Explorer](https://explorer-mezame.shardeum.org/account/0x62101bd18f7466E86D8792b16aEE50ed027fD5D1)

### `TradeAgreement.sol` (Solidity `0.8.28`)

The core contract in [`contracts/contracts/TradeAgreement.sol`](contracts/contracts/TradeAgreement.sol) implements two primary workflows:

1. **Trade Lifecycle State Machine**
   - States: `CREATED` -> `AGREED` -> `IN_DELIVERY` -> `DELIVERED` -> `COMPLETED`
   - **Role-Based Modifiers:** `onlyFarmer`, `onlyTrader`, and `onlyTransporter` restrict who can invoke each transition.
   - **Payment Guard:** `completeTrade(uint256 tradeId)` requires `bytes(trades[tradeId].utrHash).length > 0`, preventing trade completion without an on-chain payment proof hash.
2. **Crop Request Lifecycle**
   - States: `OPEN` -> `ACCEPTED` -> `CANCELLED`
   - Traders publish open demand via `createCropRequest`, and farmers fulfill them via `acceptCropRequest`, which automatically creates a linked `Trade` record.
3. **On-Chain Events**
   - `TradeCreated(uint256 id, address farmer, address trader, string cropName)`
   - `StateUpdated(uint256 id, State newState, address by)`
   - `PaymentProofAdded(uint256 id, string utrHash)`
   - `RequestCreated(uint256 requestId, address trader, string cropName)`
   - `RequestAccepted(uint256 requestId, address farmer, uint256 tradeId)`

---

## Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Web** | Next.js 15, React 19, TypeScript 5, Tailwind CSS 4, Radix UI, Recharts, TanStack Query, `qrcode.react`, `html5-qrcode` |
| **Mobile** | Expo SDK 52, React Native 0.76, React 18, TypeScript 5 |
| **Backend** | Node.js (v18+), Express 4, Mongoose 8, JWT (`jsonwebtoken`), `bcryptjs`, Multer, Zod |
| **Database** | MongoDB (with `mongodb-memory-server` fallback for local demo execution) |
| **Blockchain** | Solidity 0.8.28, Hardhat (ESM) + `@nomicfoundation/hardhat-toolbox`, `ethers` v6, Shardeum Mezame Testnet |
| **Payments** | Razorpay SDK (UPI order creation and HMAC-SHA256 webhook verification) |
| **Monorepo** | Turborepo (`turbo` v2.5), npm workspaces |
| **Shared Packages** | `@agrochain/api` (Axios), `@agrochain/store` (Zustand 5), `@agrochain/ui`, `@agrochain/blockchain` (`ethers` v6) |

---

## Project Structure

```text
AgroChain/
├── apps/
│   ├── web/                    # Next.js 15 web application (farmer, trader, FPO, mandi views)
│   └── mobile/                 # Expo React Native application scaffold
├── backend/
│   ├── server.js               # Express entry point & route mounting
│   ├── scripts/                # Demo database seeding and inspection utilities
│   └── src/
│       ├── config/             # MongoDB connection with in-memory fallback
│       ├── middleware/         # JWT auth, Multer uploads, error handler
│       ├── models/             # Mongoose schemas (User, Trade, Listing, CropRequest, WalletKey, etc.)
│       ├── routes/             # REST API endpoints
│       └── services/           # blockchainRelay, walletManager, razorpayService, mandi-intelligence
├── contracts/
│   ├── contracts/              # TradeAgreement.sol
│   ├── scripts/                # Hardhat deployment and address check scripts
│   ├── test/                   # Hardhat contract unit tests
│   └── deployed.json           # Deployed contract address and ABI
├── packages/
│   ├── api/                    # Shared Axios client and typed API modules
│   ├── blockchain/             # Read-only Shardeum contract reader
│   ├── store/                  # Zustand stores and delivery bundling logic
│   └── ui/                     # Shared UI components (TradeCard, Timeline, QRDisplay, etc.)
├── docs/
│   └── technical/              # Technical module documentation (Mandi Intelligence)
├── assets/
│   └── screenshots/            # Product UI screenshots
├── package.json                # Root workspace configuration
└── turbo.json                  # Turborepo task pipeline
```

---

## Getting Started

### Prerequisites

- **Node.js** `>= 18.0.0` and **npm** `>= 9.0.0`
- **MongoDB** (optional for local development: if `MONGODB_URI` is unset or points to `localhost:27017` without a local instance, `backend/src/config/database.js` automatically starts an in-memory `mongodb-memory-server` instance)
- **Shardeum Mezame Testnet SHM** from the [Shardeum Faucet](https://faucet-mezame.shardeum.org) for the relay wallet if submitting live transactions

### 1. Clone and Install

```bash
git clone https://github.com/sachdeva-aarushi/AgroChain.git
cd AgroChain
npm install
```

### 2. Configure Environment

Copy `backend/.env.example` to `backend/.env` and fill in the required values (see [Environment Variables](#environment-variables)).

### 3. Run the Monorepo

Start all workspaces concurrently via Turborepo:

```bash
npm run dev
```

Or run individual services and applications:

```bash
# Backend API (port 5000)
npm --workspace=backend run dev

# Web application (port 3000)
npm --workspace=web run dev

# Mobile Expo development server
npm --workspace=mobile run start
```

### 4. Smart Contract Testing and Deployment

```bash
cd contracts
npm install
npx hardhat test
npx hardhat run scripts/deploy.js --network mezame
```

---

## Environment Variables

### Backend (`backend/.env`)

Reference template: [`backend/.env.example`](backend/.env.example)

| Variable | Required | Description |
| :--- | :--- | :--- |
| `PORT` | No | Express server port (defaults to `5000`) |
| `MONGODB_URI` | No | MongoDB connection string; falls back to in-memory server if omitted |
| `JWT_SECRET` | Yes | Secret key used to sign and verify JWT tokens |
| `JWT_EXPIRES_IN` | No | Token expiration duration (default `7d`) |
| `ENCRYPTION_KEY` | Yes | 32-byte key used for AES-256-CBC encryption of user wallet private keys |
| `RELAY_PRIVATE_KEY` | For on-chain relay | Private key of the funded Shardeum relay wallet |
| `CONTRACT_ADDRESS` | No | Overrides the address in `contracts/deployed.json` |
| `SHARDEUM_RPC` / `SHARDEUM_RPC_URL` | No | Shardeum JSON-RPC endpoint (defaults to `https://api-mezame.shardeum.org`) |
| `RAZORPAY_KEY_ID` | For live UPI | Razorpay API key ID (uses mock orders if unset) |
| `RAZORPAY_KEY_SECRET` | For live UPI | Razorpay API key secret |
| `RAZORPAY_WEBHOOK_SECRET` | For webhooks | Razorpay webhook HMAC secret |
| `MANDI_GOV_API_KEY` | For Mandi Intel | Government of India `data.gov.in` API key |
| `PINATA_API_KEY` | Optional | Pinata IPFS API key |
| `PINATA_SECRET_KEY` | Optional | Pinata IPFS secret key |
| `GOOGLE_CLIENT_ID` | Optional | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Optional | Google OAuth client secret |

### Web (`apps/web/.env.local`) & Blockchain Package

| Variable | Description |
| :--- | :--- |
| `NEXT_PUBLIC_API_URL` | Backend base URL (defaults to `http://localhost:5000/api`) |
| `NEXT_PUBLIC_CONTRACT_ADDRESS` | Optional override for `contracts/deployed.json` address |
| `NEXT_PUBLIC_RPC_URL` | Optional override for Shardeum Mezame RPC URL |

---

## Security Considerations

- **Authentication & Passwords:** User routes are protected via Bearer JWT tokens (`backend/src/middleware/auth.js`), and passwords are hashed with `bcryptjs`.
- **Custodial Wallet Key Encryption:** User private keys generated by `walletManager.js` are encrypted at rest using AES-256-CBC with a random 16-byte IV and `ENCRYPTION_KEY`.
- **Relay Transaction Model:** Because the relay wallet signs and submits transactions on behalf of users in `blockchainRelay.js`, the relay key must be kept strictly server-side and funded only as needed.
- **Payment Proof Integrity:** Razorpay webhooks are verified using HMAC-SHA256 when `RAZORPAY_WEBHOOK_SECRET` is configured (development mode logs a warning and bypasses verification if unset). Raw UTR identifiers are hashed with SHA-256 before being written on-chain.
- **Smart Contract Guards:** `TradeAgreement.sol` enforces state progression checks and requires a non-empty `utrHash` before `completeTrade` can succeed.
- **Web Security Headers:** `apps/web/next.config.ts` configures a `Content-Security-Policy` header with `frame-ancestors 'none'`.

---

## Limitations and Future Scope

### Current Implementation Status

- **Implemented:** Next.js 15 web application (`apps/web`), Express/MongoDB backend (`backend`), `TradeAgreement.sol` deployed on Shardeum Mezame Testnet, shared TypeScript packages (`@agrochain/api`, `@agrochain/store`, `@agrochain/ui`, `@agrochain/blockchain`), and the Mandi Intelligence analytics module.
- **Incomplete / In Progress:**
  - `apps/mobile/App.tsx` is currently an Expo starter template and does not yet render the full trade and marketplace screens.
  - `packages/api/src/client.ts` reads auth tokens from browser `localStorage`, which requires a native `AsyncStorage` adapter for full React Native support.
  - `contracts/deployed.json` lists `chainId: 8082` in its metadata while `contracts/hardhat.config.js` and `backend/src/services/blockchainRelay.js` target `8119` (Shardeum Mezame Testnet).
  - `contracts/TradeLifecycle.sol` remains as an earlier contract draft alongside the active `contracts/contracts/TradeAgreement.sol`.

### Future Scope

- Complete the React Native mobile screens in `apps/mobile` using `@agrochain/ui` and native `AsyncStorage`.
- Enable decentralized document storage on IPFS via Pinata for quality certificates and invoices.
- Transition from custodial relay signing to user-signed meta-transactions (EIP-2771) and deploy to Shardeum mainnet.

---

## License

This project is licensed under the **MIT License**. See the `SPDX-License-Identifier: MIT` header in [`contracts/contracts/TradeAgreement.sol`](contracts/contracts/TradeAgreement.sol).
