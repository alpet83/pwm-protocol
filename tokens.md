# PayWall Mark (PWM) Token Specification & Distribution Architecture

This document contains the official smart contract tracking data, current distribution status, and the long-term cryptographic migration protocol for the PayWall Mark (PWM) ecosystem assets.

## 1. Smart Contract Reference

The preliminary tradeable utility assets for the PayWall Mark infrastructure are currently operational on the following networks:

* **BNB Smart Chain (BEP-20 Token):** 
  * Total Supply: **3,000,000,000 (3 Billion) PWM**
  * Contract Address: `0xa6e53d4aac521af9161fa2cc0737a84c45a08b74`
  * Block Explorer: [BscScan Read Contract](https://bscscan.com/address/0xa6e53d4aac521af9161fa2cc0737a84c45a08b74#readContract)

* **Solana Network (SPL Token):** 
  * Total Supply: **2,100,000,000 (2.1 Billion) PWM**  
  * Contract Address: `PWMGiLDpgah45dxNngTYPxZH3TYjWxxZXFmJjefbM4U`
  * Block Explorer: [Solscan Explorer](https://solscan.io/token/PWMGiLDpgah45dxNngTYPxZH3TYjWxxZXFmJjefbM4U)

---

## 2. Supply Allocation & Tokenomics Overview

The total aggregate token emission deployed across the smart contracts is fixed at exactly **5,100,000,000 (5.1 Billion) tokens**. The allocation matrix accounts for the entire emission:

* **Ecosystem, Platform & Founder Reserve (66.08%):** 3,370,000,000 (3.37 Billion) tokens are held by the project founder and the platform treasury. These assets are excluded from active market circulation and are explicitly reserved for future core infrastructure backing, developer grants, and strategic liquidity support.
* **Ecosystem Users & Developer Allocation (33.92%):** 1,730,000,000 (1.73 Billion) tokens are fully assigned to the core system participants (developers and early stakeholders rewarded through historical Novacoin staking metrics).

### Mint Authority & Structural Issuance Policy

Technically, the minting authority for the Solana network deployment remains assigned to the deployer address, while the BNB Smart Chain contract contains no operational mint functions. From an ecosystem perspective, there is zero operational or economic necessity for any additional token emission beyond the fixed aggregate supply of 5.1 Billion. The mint authority on Solana is preserved strictly as a legacy technical artifact of the initial multi-chain deployment phase. The project operates under a fixed-ledger policy where the current token supply serves strictly as a static accounting mechanism for historical stakeholders, with no mechanisms or intentions to generate market demand or alter the circulation metrics prior to the planned mainnet migration.

---

## 3. Current Distribution & Custody State

As of the current transitional phase, the 1.73 Billion distributed tokens are managed under a hybrid custody model:

* **Centralized Platform Balances (33.59% of Total Supply):** Exactly **1,713,000,000 tokens** remain held securely within the inner platform's centralized database tracking. Users retain these assets on-platform as they progressively evaluate on-chain environments before triggering a physical withdrawal.
* **Active On-Chain Circulating Supply (0.33% of Total Supply):** **17,000,000 tokens** have been voluntarily withdrawn on-chain by participants into decentralized Web3 wallets and are actively deployed across liquidity pools (such as the Raydium CLMM framework on Solana).

There are no force-withdrawal scripts active on the platform; users manage their transition manually based on native mainnet readiness parameters.

### Ecosystem Incentives: Testing and Bug Bounty Framework

To support the ongoing verification of the core Rust-based node stack (`pwmd`, `pwm-core`), a dedicated allocation from the platform's reserve—including assets accumulated via episodic founder buybacks—may be dynamically deployed for ecosystem security. These tokens are explicitly designated for distribution to external software testers, protocol developers, and participants in future bug bounty programs. This framework ensures that any marginal token circulation changes are directly tied to verifiable technical contributions, stress-testing milestones, and cryptographic audits of the anti-spam infrastructure leading up to the mainnet deployment.

---

## 4. Mainnet Migration Framework & 2032 Horizon

The multi-chain tokens on Solana and BNB Smart Chain are temporary utility accounting tools. They function as a ledger of entitlement for the future native standalone cryptocurrency of the PayWall Mark protocol.

### Migration Rules:
1. **The Native 5-Phase Claiming Structure:** The mainnet deployment allocates a dedicated segment of native coins via an IPv4 address capping mechanism (up to 4.2 Billion native coins per phase). 
2. **Episodic Buybacks:** The project founder conducts intermittent open-market buybacks of the multi-chain tokens during the interim operational phases.
3. **The Unclaimed Swap Pool:** Multi-chain tokens that remain outstanding in the market after the completion of the 5 full mainnet claim cycles will be eligible for conversion into the remaining unclaimed mainnet coins.
4. **Timeline Execution:** Due to the technical duration of the anti-spam network rollout and the multi-phase claiming mechanism, the proportional conversion window is structurally calculated to execute **no earlier than 2032**. This extended timeline allows long-term participants to maximize utility by provisioning liquidity across DEX venues while the protocol matures.


*Note: Distribution values are valid as per the snapshot taken on October 21, 2026.*
