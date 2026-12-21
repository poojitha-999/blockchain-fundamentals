# Blockchain Fundamentals — 6-Day Complete Guide & Notes

A beginner-friendly reference covering blockchain architecture, decentralization, Ethereum fundamentals, the EVM, wallets, transactions, gas mechanics, blocks, and smart contracts.

---

## Table of Contents
1. [Day 1: Blockchain Architecture](#day-1-blockchain-architecture)
2. [Day 2: Centralized vs. Decentralized Systems](#day-2-centralized-vs-decentralized-systems)
3. [Day 3: Ethereum Fundamentals](#day-3-ethereum-fundamentals)
4. [Day 4: EVM, Nodes & Consensus](#day-4-evm-nodes--consensus)
5. [Day 5: Wallets, Accounts & Transactions](#day-5-wallets-accounts--transactions)
6. [Day 6: Gas, Blocks & Smart Contracts](#day-6-gas-blocks--smart-contracts)

---

## Day 1: Blockchain Architecture

A **blockchain** is a distributed, append-only digital ledger replicated across a peer-to-peer (P2P) network of computers (nodes). Data is grouped into **blocks**, and each block is cryptographically linked to the previous block using a hash function (such as **SHA-256**).

### Core Properties
* **Hash Linking:** Every block stores the hash of the block right before it (`Prev Hash`).
* **Avalanche Effect:** Changing even one character in an old block alters its hash and breaks the link to every block that follows.
* **Immutability & P2P Sync:** Every full node stores a synchronized copy of the ledger and rejects tampered blocks.

### Architecture Diagram
```mermaid
flowchart LR
    subgraph Chain["Immutable Block Chain"]
        direction LR
        B0["<b>Block 0 (Genesis)</b><br/>Prev Hash: 0000...0000<br/>Tx Data: Initial State<br/>Nonce: 2083236893<br/><b>Hash: 0000842d...</b>"]
        B1["<b>Block 1</b><br/>Prev Hash: 0000842d...<br/>Tx Data: Alice -> Bob 5 BTC<br/>Nonce: 45219<br/><b>Hash: 0000e4b8...</b>"]
        B2["<b>Block 2</b><br/>Prev Hash: 0000e4b8...<br/>Tx Data: Bob -> Carol 2 BTC<br/>Nonce: 91804<br/><b>Hash: 000091ac...</b>"]

        B0 ==> B1
        B1 ==> B2
    end

    subgraph P2P["Distributed P2P Network"]
        direction TB
        N1(("Node A<br/>(Full Ledger)"))
        N2(("Node B<br/>(Full Ledger)"))
        N3(("Node C<br/>(Full Ledger)"))
        N1 <--> N2
        N2 <--> N3
        N3 <--> N1
    end

    Chain -. "Synchronized across all peers" .-> P2P
```

---

## Day 2: Centralized vs. Decentralized Systems

In a **centralized system**, a single authority controls the server, data, and rules. In a **decentralized system**, control is distributed across independent nodes that follow shared consensus rules (achieving **Byzantine Fault Tolerance** even if some nodes act maliciously).

| Feature | Centralized System | Decentralized System |
| :--- | :--- | :--- |
| **Control & Authority** | Single company, bank, or server | Distributed across a P2P network of nodes |
| **Single Point of Failure** | Yes — if the central server goes down, the app stops | No — the network stays online as long as nodes run |
| **Trust Model** | Users trust the intermediary | Trust is minimized via cryptography and consensus |
| **Data Transparency** | Stored privately; editable by admins | Publicly auditable and tamper-evident |
| **Speed & Cost** | Usually very fast and cheap | Typically slower due to global validation |
| **Examples** | Traditional banks, AWS, Google, Instagram | Bitcoin, Ethereum, BitTorrent |

---

## Day 3: Ethereum Fundamentals

Proposed in 2013 by **Vitalik Buterin** (launched in 2015), **Ethereum** is an open-source, programmable blockchain. Unlike Bitcoin (focused mainly on peer-to-peer digital money), Ethereum lets developers deploy smart contracts and decentralized applications (**dApps**).

### Coin vs. Token
| Feature | Coin | Token |
| :--- | :--- | :--- |
| **Blockchain** | Has its own native blockchain | Built **on top of** an existing blockchain |
| **Purpose** | Digital money, gas fees, securing the network | App utility, stablecoins, voting, NFTs |
| **Examples** | Bitcoin (BTC), Ether (ETH), Solana (SOL) | USDT, LINK, UNI (built on Ethereum) |

### Key Ecosystem Concepts
* **Ether (ETH):** Ethereum's native currency used to pay gas fees and reward validators.
* **dApps:** Applications combining a standard frontend with a smart contract backend on Ethereum.
* **DAOs:** Organizations governed transparently by smart contracts and token-holder voting.
* **Hard Fork vs. Soft Fork:**
  * *Hard Fork:* Non-backward-compatible upgrade that splits the chain (e.g., **ETH vs. Ethereum Classic** after the 2016 DAO hack).
  * *Soft Fork:* Backward-compatible upgrade that tightens rules without splitting the chain (e.g., Bitcoin **SegWit**).

---

## Day 4: EVM, Nodes & Consensus

### Dual-Client Node Architecture (Proof of Stake)
Every full Ethereum node runs two separate programs communicating over the **Engine API**:
* **Execution Client:** Handles pending transactions (mempool), runs the **EVM**, and updates world state. *(Examples: Geth, Nethermind, Reth).*
* **Consensus Client:** Handles Proof-of-Stake logic—block proposals, validator attestations, fork-choice, and finality. *(Examples: Lighthouse, Prysm, Teku).*

### Ethereum Node Types
| Node Type | What It Stores | Primary Use Case |
| :--- | :--- | :--- |
| **Full Node (Pruned)** | Full blockchain validation + recent state (older states pruned) | Standard validation and verification |
| **Archive Node** | Complete historical state snapshot for **every block** since Genesis | Block explorers (Etherscan) and analytics |
| **Light Node** | Block headers only | Mobile wallets and low-storage devices |

### EVM & Transaction Flow Diagram
```mermaid
flowchart TD
    subgraph UserDevice["Off-Chain: User Wallet (EOA)"]
        W1["1. Build Tx Payload<br/>(to, value, nonce, gasLimit, maxFee)"]
        W2["2. Sign Keccak-256 Hash<br/>with Private Key (v, r, s)"]
        W1 --> W2
    end

    subgraph Network["P2P Network & Mempool"]
        RPC["3. Broadcast via JSON-RPC<br/>(eth_sendRawTransaction)"]
        MP[("4. Public Mempool<br/>(Pending Txs Sorted by Tip)")]
        RPC --> MP
    end

    subgraph ValidatorNode["On-Chain: Ethereum Validator Node"]
        direction TB
        CC["<b>Consensus Client</b><br/>(PoS Finality & Attestations)"]
        EC["<b>Execution Client</b><br/>(Picks Txs & Updates State)"]

        subgraph EVM["Ethereum Virtual Machine (Sandbox)"]
            Bytecode["Smart Contract Bytecode"]
            Gas["Gas Meter"]
        end

        State[("<b>World State (Merkle Patricia Trie)</b><br/>EOA Balances, Nonces & Contract Storage")]

        CC <== "Engine API" ==> EC
        EC --> EVM
        EVM --> State
    end

    W2 -- "Signed Tx Bytes" --> RPC
    MP -- "5. Block Assembly" --> EC
```

---

## Day 5: Wallets, Accounts & Transactions

A crypto wallet **does not store coins**—coins live on the blockchain ledger. A wallet stores your **Private Key** (used to sign transactions) and reads your balance from the chain.

### Key Lengths (Bitcoin & Ethereum)
* **Private Key:** 256-bit secret number (**64 hex characters**).
* **Public Key:** Derived one-way from the private key (**66 hex characters** compressed).
* **Ethereum Address:** Last 20 bytes of the Keccak-256 hash of the public key, prefixed with `0x` (**42 characters**).

### Ethereum Accounts: EOA vs. Contract Account
Every Ethereum account stores 4 fields on-chain: `nonce`, `balance`, `codeHash`, and `storageRoot`.

| Feature | Externally Owned Account (EOA) | Contract Account |
| :--- | :--- | :--- |
| **Controlled By** | Human via a **Private Key** | On-chain **Smart Contract Bytecode** |
| **Can Initiate Txs?** | Yes | No — runs only when triggered |
| **Nonce Purpose** | Counts outgoing transactions (`0, 1, 2...`) to enforce ordering & block replay attacks | Counts contracts created by the contract |

### UTXO Model (Bitcoin) vs. Account Model (Ethereum)
* **UTXO Model (Bitcoin):** Spend whole unspent outputs and send change back to yourself. `Fee = Sum(Inputs) - Sum(Outputs)`.
* **Account Model (Ethereum):** Works like a bank balance. Wallets build a transaction payload, sign its hash **off-chain**, and broadcast it to an RPC node.

---

## Day 6: Gas, Blocks & Smart Contracts

If you think of Ethereum as a global, decentralized computer:
1. **Smart Contracts** are the programs running on it.
2. **Blocks** are the permanent pages where completed work is saved.
3. **Gas** is the fuel required to run those programs safely.

### 1. Smart Contracts
A **smart contract** is a self-executing program stored directly on the Ethereum blockchain using `if -> then` logic.
* **Vending Machine Analogy:** Insert money, press a button, and the machine releases the item automatically—no middleman needed.
* **On-Chain & Immutable:** Lives at its own address (`0x...`) without a private key, and deployed code cannot be altered.

```mermaid
flowchart LR
    User["User Wallet (EOA)"] -- "Calls Function" --> SC["Smart Contract<br/>(On-Chain Code)"]
    SC --> Check{"Conditions<br/>Met?"}
    Check == "Yes" ==> Pay["Execute Action<br/>(Transfer ETH / Update State)"]
    Check -. "No" .-> Revert["Revert Changes<br/>(Action Cancelled)"]
```

### 2. Gas & EIP-1559 Fees
Every operation inside the **EVM** costs **Gas** to prevent infinite loops and spam.

$$\text{Total Gas Fee} = \text{Gas Used} \times (\text{Base Fee} + \text{Priority Fee})$$

* **Base Fee (Burned):** Mandatory minimum price adjusted by network demand; **permanently destroyed** when finalized.
* **Priority Fee (Tip):** Optional tip paid to the **validator** for faster inclusion.
* **Gas Limit:** Maximum gas units allowed. If exceeded, state changes roll back—but spent gas is still paid.

```mermaid
flowchart TD
    Tx["User Sends Transaction"] --> Limit{"Within<br/>Gas Limit?"}
    Limit == "Yes" ==> Exec["EVM Executes Code"]
    Exec --> Fee["Total Fee = Gas Used x (Base + Tip)"]
    Fee --> Burn[("Base Fee<br/>(Burned Forever)")]
    Fee --> Val["Priority Tip<br/>(Paid to Validator)"]
    Limit -. "No (Out of Gas)" .-> Fail["State Rolled Back<br/>(Spent Gas Still Paid)"]
```

### 3. Blocks
Validators pull pending transactions from the **mempool**, run them in the EVM, and bundle them into a **Block** linked to the previous block via `Prev Hash`.

```mermaid
flowchart LR
    subgraph Mempool["Waiting Area"]
        MP[("Public Mempool<br/>(Pending Txs)")]
    end

    subgraph Chain["Permanent Ledger"]
        B1["Block 100<br/>Prev Hash: 0x00a1...<br/>Hash: 0x99f2..."]
        B2["Block 101<br/>Prev Hash: 0x99f2...<br/>Hash: 0x44c8..."]
        B1 ==> B2
    end

    MP -- "Validator Picks High-Tip Txs" --> B2
```

### Putting It All Together
```mermaid
flowchart TD
    subgraph User["Off-Chain"]
        W["Wallet (EOA)"] -- "Sign & Send Tx" --> RPC["RPC Node"]
    end

    subgraph Network["On-Chain Execution"]
        RPC --> MP[("Mempool")]
        MP --> V["Validator Node"]
        V --> SC["Smart Contract<br/>(Runs in EVM)"]
        SC -- "Consumes Gas" --> B["New Block<br/>(Appended to Chain)"]
    end
```
