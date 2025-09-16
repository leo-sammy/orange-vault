# 🟠 OrangeVault Protocol

**OrangeVault** is an intelligent asset orchestration protocol designed for **Bitcoin Layer 2**, built on the **Stacks blockchain**. It enables automated, algorithm-driven portfolio construction, rebalancing, and performance optimization for multi-token digital asset portfolios — all underpinned by Bitcoin's Proof-of-Work security.

---

## 🌐 System Overview

OrangeVault bridges traditional financial portfolio management with decentralized infrastructure, delivering secure, gas-efficient, and user-friendly tools for retail and institutional investors.

Key capabilities include:

* 📊 **Customizable Portfolio Creation**
  Create multi-asset portfolios with up to 10 tokenized assets, each with defined allocation weights.

* 🤖 **Intelligent Rebalancing Engine**
  Automatically triggers rebalancing based on time thresholds and allocation drift (24-hour by default).

* 🛡️ **Risk-Aware, Secure Management**
  Includes allocation validations, user portfolio segregation, and robust permissioning.

* 💡 **Analytics-Ready Data Structures**
  Ready for frontend dashboards and analytics integrations.

---

## 🏛️ Contract Architecture

The OrangeVault protocol is implemented as a **modular Clarity smart contract**, organized into:

### 🔐 Access Control & Configuration

* **`protocol-owner`**: Owner of the protocol with permission to transfer ownership.
* **`protocol-fee`**: Management fee in basis points (default: 25 = 0.25%).

### 📦 Portfolio Management

* **Portfolios (Map)**: Registry of all user-created portfolios.
* **PortfolioAssets (Map)**: Stores asset-level allocation and metadata for each portfolio.
* **UserPortfolios (Map)**: Keeps a list of portfolio IDs per user (max 20 portfolios/user).

### ⚙️ System Constants

* `MAX-TOKENS-PER-PORTFOLIO = 10`
* `BASIS-POINTS = 10,000` (for percentage calculations)

---

## 🧩 Data Flow

### 📁 Portfolio Creation

1. **User Input**: A list of token addresses and percentage allocations.
2. **Validation**: Checks for length mismatch, valid percentages, and token ID bounds.
3. **Storage**:

   * Registers a new entry in `Portfolios`.
   * Initializes `PortfolioAssets` for each token.
   * Associates the portfolio with the user in `UserPortfolios`.

---

### 🔁 Rebalancing

1. **Trigger**: Public `rebalance-portfolio` function callable by portfolio owner.
2. **Logic**:

   * Checks if at least 144 blocks (\~24 hours) have passed since the last rebalance.
   * Updates `last-rebalanced` field.
   * (Future versions can calculate asset transfers and invoke token swaps.)

---

### 🔧 Allocation Update

1. **Caller**: Must be the portfolio owner.
2. **Function**: `update-portfolio-allocation`
3. **Validation**: Ensures valid token ID and percentage range.
4. **Action**: Updates the `target-percentage` for the selected token in `PortfolioAssets`.

---

## 🛠️ Contract Functions

### ✅ Public Functions

| Function                                                           | Description                              |
| ------------------------------------------------------------------ | ---------------------------------------- |
| `create-portfolio (tokens, percentages)`                           | Create a new diversified portfolio       |
| `rebalance-portfolio (portfolio-id)`                               | Trigger rebalancing (updates timestamp)  |
| `update-portfolio-allocation (portfolio-id, token-id, percentage)` | Modify allocations of existing assets    |
| `initialize (new-owner)`                                           | Transfer protocol ownership (admin only) |

---

### 🔍 Read-Only Functions

| Function                                       | Description                                 |
| ---------------------------------------------- | ------------------------------------------- |
| `get-portfolio (id)`                           | Fetch portfolio metadata                    |
| `get-portfolio-asset (portfolio-id, token-id)` | View asset data within a portfolio          |
| `get-user-portfolios (user)`                   | List of portfolios owned by a user          |
| `calculate-rebalance-amounts (portfolio-id)`   | Returns whether portfolio needs rebalancing |

---

## 🔐 Error Handling

The protocol uses descriptive error constants:

| Error Code | Description                     |
| ---------- | ------------------------------- |
| `u100`     | Not authorized                  |
| `u101`     | Invalid portfolio               |
| `u102`     | Insufficient balance (reserved) |
| `u103`     | Invalid token                   |
| `u104`     | Rebalance failed                |
| `u105`     | Portfolio already exists        |
| `u106`     | Invalid percentage              |
| `u107`     | Token limit exceeded            |
| `u108`     | Length mismatch                 |
| `u109`     | User storage failed             |
| `u110`     | Invalid token ID                |

---

## 🔐 Security Considerations

* All state-modifying functions are protected by ownership or admin checks.
* Max tokens, valid percentage ranges, and length checks prevent malformed or malicious input.
* Contract does not hold assets directly — token transfer integrations can be layered securely on top (future extension).

---

## 🚀 Future Roadmap

* 🔄 On-chain rebalancing logic with price oracles (via Stacks SIP-010 tokens + price feeds)
* 📈 Performance analytics dashboard with real-time metrics
* 🧠 Strategy vaults with auto-compounding and reward management
* 💼 Institutional vault integration (multi-sig, custodial support)

---

## 📎 Integration Notes

* Can be integrated with SIP-010 tokens or custom wrapper tokens for compatibility.
* Designed for seamless frontend integration via Clarity SDK / stacks.js.

---

## 🧾 License

This protocol is released under the MIT License.

---

## 🧠 Author

**OrangeVault Protocol**
Maintained by core contributors from the Bitcoin + Stacks ecosystem.
