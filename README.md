# Winmar Tech Chain (WTC) - Official Documentation

Winmar Tech Chain (WTC) is a high-performance Layer-1 blockchain network built on a Proof-of-Authority (PoA - Clique) consensus algorithm. Developed by **WINMAR CAPITAL LIMITED** (UK, Reg: 16590692), WTC is optimized for microfinance applications, sovereign asset creation (WRC-20 and WRC-721), and IoT DePIN integrations.

This repository serves as the official documentation registry and public configuration directory for the Winmar Tech Chain network.

---

## 🏗️ Network Parameters

To connect to the Winmar Tech Chain network via MetaMask or third-party web3 applications, use the following configuration:

*   **Network Name:** Winmar Tech Chain
*   **Currency Symbol:** WTC
*   **Chain ID:** `2640162` (Hex: `0x284922`)
*   **Official RPC Endpoint:** `https://winmar.tech/rpc`
*   **Official Block Explorer:** `https://winmar.tech/explorer`
*   **Consensus Mechanism:** Proof-of-Authority (Clique)

---

## 🪙 Genesis Supply Allocation &amp; Treasury Wallet Registry

The initial supply of WTC at the Genesis Block (Block 0) is hardcoded at **150,000,000 WTC**. WTC has a deflationary model (EIP-1559 gas fee burn mechanics) ensuring a fixed maximum cap.

Below are the official attributed wallets representing Winmar Holdings and the development team:

### 1. Ecosystem Treasury Wallet
*   **Address:** `0x7fCDab2500300768259699e2c07e6b86193DE583`
*   **Role:** Treasury Reserve &amp; Collateral Backing
*   **Description:** This treasury address holds the core WTC genesis reserves and serves as the reserve vault backing the WINT stablecoin (collateralized 1:1 against USD-valued corporate bonds).

### 2. Developer &amp; Operational Wallet
*   **Address:** `0xa4fa508951F4777bf23A9cfCb9776997F513132B`
*   **Role:** Developer Team Allocation &amp; Operational Fund
*   **Description:** Dedicated wallet containing allocations for the core developer team, platform infrastructure upgrades, ecosystem onboarding incentives, and developer operations.

### 3. Gas Faucet Wallet
*   **Address:** `0x89B41C2b0602FB753Ed504A7cAA477a75beb84cF`
*   **Role:** Public Onboarding Gas Faucet (Operational)
*   **Description:** Funded by the treasury to distribute minor fractional amounts of WTC daily to onboarding users for transaction gas fees.

---

## 📜 Core Ecosystem Smart Contracts

These are the official smart contracts deployed on the Winmar Tech Chain Mainnet:

| Contract Name | Contract Address | Role / Function |
| :--- | :--- | :--- |
| **WINT Token** | `0x1995Ae9755D59caf946C677F4c543e4D2E94EBB3` | Core utility stablecoin pegged 1:1 to USD |
| **WINT Staking V3** | `0xb022812873197FB8719F2a1F00cec442997fEBD7` | Staking yield distribution contract |
| **WinEx DEX Router** | `0x7c3813b8e57653f7DBA22Ec9BF72546716c8f868` | Decentralized AMM swap router (Uniswap V2 Fork) |
| **WinNerd Mining Pool** | `0xecfB8C535DC2212d672BB90cAb5756771EA37178` | IoT DePIN hardware mining reward pool |
| **Token Factory** | `0xf1980012d85E8AdAaD5A0FCEa630d27881941056` | Launchpad factory for no-code WRC-20 creation |
| **Document Authenticator** | `0x06Ab9f237F1A9D11C80a5Cd7BA5Dec49894A7d7d` | Cryptographic document verification registry |
| **Wrapped USDT (WUSDT)** | `0x3474ee36B6a7DA654CBCd2D3c9c3EbEB9b9CdcdD` | Wrapped USDT bridge asset |
| **Wrapped USDC (WUSDC)** | `0x0D105869810500387f3046cf648C14F8BD478570` | Wrapped USDC bridge asset |

---

## 🛡️ Verification &amp; Security

This repository, alongside the official site [winmar.tech](https://winmar.tech), forms the source of truth for the Winmar Tech Chain network. All addresses and contracts listed above are audited, authenticated, and owned by Winmar Capital Limited.

For security inquiries or verification requests (including Arkham verification details), please contact our team at `support@winmar.tech`.
