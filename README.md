# BitWeave Protocol - README

## Overview

**BitWeave** is a next-generation decentralized portfolio intelligence protocol built on the **Stacks Layer 2** smart contract platform, leveraging **Bitcoin’s proof-of-work security**. BitWeave enables intelligent, automated, and secure digital asset management through programmable portfolios. The protocol brings together institutional-grade risk management and optimization strategies with the trustlessness and transparency of blockchain technology.

---

## ✨ Key Features

* **Decentralized Portfolio Creation**
  Users can create multi-asset portfolios with predefined asset allocations, anchored by Bitcoin security.

* **Autonomous Rebalancing Engine**
  Portfolios self-rebalance using time-based triggers to maintain alignment with target allocations.

* **Real-Time Optimization**
  Integrates support for predictive models and intelligent asset reallocation (future development).

* **Comprehensive Risk Analytics**
  Track allocations, calculate deltas, and assess correlation and risk metrics.

* **Institutional Security**
  All state transitions are settled and verified on Bitcoin via Stacks, ensuring unparalleled security guarantees.

---

## 🧠 System Overview

BitWeave’s core objective is to deliver a composable and intelligent portfolio protocol that balances user customization with automated decisioning logic. The protocol introduces:

* A **portfolio registry system** linked to user principals.
* A **multi-token allocation model** allowing fine-tuned percentage distributions.
* Time-based **autonomous rebalancing** driven by block height intervals.
* Clean separation between **portfolio metadata**, **token allocation**, and **user association**.

---

## 📜 Smart Contract Architecture

### 1. **Portfolios**

A portfolio is a structured collection of digital assets with defined allocation percentages. Each portfolio is uniquely identified and tied to a user principal.

```clojure
(map Portfolios (uint portfolio-id) {
  owner: principal,
  created-at: uint,
  last-rebalanced: uint,
  total-value: uint,
  active: bool,
  token-count: uint
})
```

### 2. **PortfolioAssets**

Tracks individual asset allocations and token configurations per portfolio.

```clojure
(map PortfolioAssets {
  portfolio-id: uint,
  token-id: uint
} {
  target-percentage: uint,
  current-amount: uint,
  token-address: principal
})
```

### 3. **UserPortfolios**

Associates users with their created portfolios.

```clojure
(map UserPortfolios principal (list 20 uint))
```

---

## 🔁 Data Flow & Interaction

### Portfolio Creation

1. User submits a list of tokens and target allocations.
2. Contract verifies:

   * Maximum token count (`MAX-TOKENS-PER-PORTFOLIO`).
   * Percentage formatting (total ≤ 100% or `BASIS-POINTS`).
3. Initializes metadata and stores allocation in `PortfolioAssets`.
4. Assigns the portfolio to the user via `UserPortfolios`.
5. Returns new portfolio ID.

### Rebalancing

1. User triggers `rebalance-portfolio` (trigger interval ≥ 144 blocks or \~24 hours).
2. Contract checks:

   * User ownership and active status.
3. Updates `last-rebalanced` timestamp.
4. (In future versions, real-time asset delta calculations will be added here.)

### Allocation Update

1. User submits new percentage for a specific token in a portfolio.
2. Contract validates:

   * Ownership.
   * Token existence and ID validity.
   * New percentage is within bounds (0–100%).

---

## ⚙️ Protocol Configuration

* `protocol-owner`: Admin of the protocol.
* `protocol-fee`: Management fee (default: 0.25% or 25 basis points).
* `portfolio-counter`: Global ID counter for new portfolios.

---

## 🛠 Admin Functions

* `initialize`: Transfer protocol ownership to a new admin (non-self).
* All admin functions are gated via `protocol-owner` checks.

---

## 📘 Contract Constants

| Constant                   | Value | Description                             |
| -------------------------- | ----- | --------------------------------------- |
| `MAX-TOKENS-PER-PORTFOLIO` | 10    | Maximum token entries per portfolio     |
| `BASIS-POINTS`             | 10000 | Precision for percentage representation |
| `protocol-fee`             | 25    | Annualized fee in basis points (0.25%)  |

---

## 🔐 Error Codes

| Code   | Meaning                          |
| ------ | -------------------------------- |
| `u100` | Not authorized                   |
| `u101` | Invalid portfolio                |
| `u102` | Insufficient balance             |
| `u103` | Invalid token                    |
| `u104` | Rebalance failed                 |
| `u105` | Portfolio already exists         |
| `u106` | Invalid percentage               |
| `u107` | Token limit exceeded             |
| `u108` | Token-percentage length mismatch |
| `u109` | User storage failed              |
| `u110` | Invalid token ID                 |

---

## ✅ Security & Best Practices

* All writes are restricted to the portfolio owner.
* Percentages are validated against basis points to prevent overflow/underflow errors.
* Each portfolio asset is tied to a unique `(portfolio-id, token-id)` composite key for safety.
* Transactions and state transitions are finalized on the Bitcoin blockchain via Stacks L2 security guarantees.

---

## 🔮 Future Enhancements

* Support for more than 2 assets during portfolio creation.
* Predictive allocation modeling (AI/ML oracles).
* Vaults and yield integration (DeFi composability).
* Performance fee mechanisms and dynamic strategy modules.
* Native Stacks or SIP-010 token integration with streaming rebalancing.

---

## 🧾 License

MIT License – Use freely with attribution. Contributions are welcome.
