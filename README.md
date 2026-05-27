# Solidity Smart Contracts Suite

A collection of decentralized application (dApp) smart contracts written in Solidity. This suite showcases implementation patterns for crowdfunding, event ticketing, lottery systems, and multi-signature wallets, along with an in-depth security and architectural analysis of each contract.

---

## 📌 Table of Contents
1. [Contracts Overview](#-contracts-overview)
2. [Detailed Contract Breakdown](#-detailed-contract-breakdown)
   - [CrowdFunding.sol](#1-crowdfundingsol)
   - [EventOrganisation.sol](#2-eventorganisationsol)
   - [Lottery.sol](#3-lotterysol)
   - [MultiSig.sol](#4-multisigsol)
3. [Architecture & Flows](#-architecture--flows)
4. [🔍 Security & Code Quality Audit (Critical Findings)](#-security--code-quality-audit-critical-findings)
5. [🚀 Compilation & Deployment Guide](#-compilation--deployment-guide)

---

## 📂 Contracts Overview

The repository contains four smart contracts, each targeting a distinct decentralized application use case:

| Contract | File | Solidity Version | Primary Features |
| :--- | :--- | :--- | :--- |
| **CrowdFunding** | [CrowdFunding.sol](file:///c:/Users/ANIK/Desktop/Solidity/CrowdFunding.sol) | `>=0.5.0 <0.9.0` | Deadline-based crowdfunding, multi-request manager spending, contributor voting power. |
| **EventContract** | [EventOrganisation.sol](file:///c:/Users/ANIK/Desktop/Solidity/EventOrganisation.sol) | `>=0.5.0 <0.9.0` | Future-dated event creation, ticket purchasing with ETH, peer-to-peer ticket transfers. |
| **Lottery** | [Lottery.sol](file:///c:/Users/ANIK/Desktop/Solidity/Lottery.sol) | `>=0.7.0 <0.9.0` | 0.01 ETH entry fee, pseudo-random winner selection using chain variables, automated prize distribution. |
| **MultiSig** | [MultiSig.sol](file:///c:/Users/ANIK/Desktop/Solidity/MultiSig.sol) | `>=0.8.2 <0.9.0` | Multi-owner wallet, transaction submission, confirmation thresholds, and multi-sig execution. |

---

## 📝 Detailed Contract Breakdown

### 1. CrowdFunding.sol
Manages a crowdfunding campaign where users contribute funds toward a specific goal within a timeframe. The manager cannot withdraw funds freely; they must create spending requests which must be voted on and approved by the contributors.

*   **Key State Variables:**
    *   `manager`: The address that deploys the contract and manages spending requests.
    *   `target`: The target funding amount in wei.
    *   `deadline`: Timestamp when the funding period ends.
    *   `raisedAmount`: Total ether raised from contributors.
    *   `contributors`: Mapping tracking individual contributions (`address => uint`).
    *   `requests`: Mapping of spending requests (`uint => Request`).
*   **Key Functions:**
    *   `sendEth()`: Allows users to contribute to the campaign before the deadline (minimum contribution is 100 wei).
    *   `refund()`: Allows contributors to reclaim their ETH if the target is not reached by the deadline.
    *   `createRequests()`: Called by the manager to create a spending request for a specific description, recipient, and amount.
    *   `voteRequest()`: Allows contributors to vote on a specific spending request (each contributor gets one vote).
    *   `makePayment()`: Called by the manager to execute a spending request, transferring funds to the recipient if it has received majority votes (`> 50%` of contributors).

---

### 2. EventOrganisation.sol (EventContract)
Allows organizers to create events, sell tickets, and lets ticket holders transfer tickets to other addresses.

*   **Key Structures & Mappings:**
    *   `Event` struct: Stores organizer address, name, date, price, total tickets, and remaining tickets.
    *   `events`: Mapping of event ID to `Event` struct details.
    *   `tickets`: Double mapping (`address => mapping(uint => uint)`) tracking how many tickets of a specific event ID a user owns.
*   **Key Functions:**
    *   `createEvent()`: Registers a new event with a name, future date, ticket price, and ticket count.
    *   `buyTicket()`: Allows users to purchase a specified quantity of tickets by paying `price * quantity` in ETH.
    *   `transferTicket()`: Transfers tickets from the caller to a specified recipient.

---

### 3. Lottery.sol
A simple lottery contract where players deposit a fixed amount of ETH (0.01 ether) to participate, and a manager triggers the winner selection process.

*   **Key State Variables:**
    *   `manager`: Owner address who coordinates the lottery.
    *   `players`: An array of payable addresses representing participants.
    *   `winner`: The address selected as the winner of the round.
*   **Key Functions:**
    *   `participate()`: Accepts exactly 0.01 ETH and registers the sender in the players list.
    *   `getBalance()`: Returns the contract balance (accessible only by the manager).
    *   `pickWinner()`: Pseudo-randomly selects a winner from the participant pool, sends the entire balance to them, and resets the player list. Requires at least 3 players.

---

### 4. MultiSig.sol
A multi-owner wallet requiring a threshold of confirmations to execute transactions.

*   **Key State Variables:**
    *   `owners`: Array containing the addresses of all wallet owners.
    *   `numConfirmationsRequired`: The minimum number of approvals needed to execute a transaction.
    *   `transactions`: Array containing all submitted `Transaction` structures.
*   **Key Functions:**
    *   `submitTransaction()`: Submits a proposed transaction and deposits the transaction value into the contract.
    *   `confirmTransaction()`: Allows owners to approve a pending transaction. Once the confirmation threshold is met, it automatically triggers execution.
    *   `executeTransaction()`: Executes a transaction by sending the stored value to the receiver.

---

## 📐 Architecture & Flows

### CrowdFunding Lifecycle Flow
```mermaid
graph TD
    Deployer[Manager deploys CrowdFunding] --> CF[CrowdFunding Contract]
    CF --> Contrib1[Contributor 1 sends ETH]
    CF --> Contrib2[Contributor 2 sends ETH]
    
    CF --> Condition{Deadline Passed?}
    Condition -- "Yes & Target Not Met" --> Refund[Contributors can call refund()]
    Condition -- "Yes & Target Met" --> ManagerReq[Manager creates spending request]
    
    ManagerReq --> Vote[Contributors vote on Request]
    Vote --> MajorityCheck{Votes > 50% of Contributors?}
    MajorityCheck -- Yes --> Execution[Manager calls makePayment()]
    Execution --> Recipient[Funds transferred to Recipient]
```

### MultiSig Wallet Flow
```mermaid
sequenceDiagram
    actor Submitter as Caller/Submitter
    actor Owner1 as MultiSig Owner 1
    actor Owner2 as MultiSig Owner 2
    participant Wallet as MultiSig Contract
    participant Recipient as Recipient Account

    Submitter->>Wallet: submitTransaction(to, value) + MsgValue
    Note over Wallet: Transaction created in pending state
    Owner1->>Wallet: confirmTransaction(txId)
    Note over Wallet: Confirm count: 1
    Owner2->>Wallet: confirmTransaction(txId)
    Note over Wallet: Confirm count: 2 (Threshold met!)
    Wallet->>Wallet: Auto-invokes executeTransaction(txId)
    Wallet->>Recipient: Sends transaction value
    Note over Wallet: Transaction marked as executed
```

---

## 🔍 Security & Code Quality Audit (Critical Findings)

During a thorough review of the codebases, several critical security vulnerabilities and bugs were identified. Below is an overview of these issues, along with recommendations for resolving them:

### 🚨 1. MultiSig.sol: Unprotected Transaction Execution (Critical Bypass)
*   **Vulnerability:** The function `executeTransaction()` in [MultiSig.sol](file:///c:/Users/ANIK/Desktop/Solidity/MultiSig.sol#L91-L105) is marked `public payable` and **lacks any validation checks** to ensure that the transaction has met the required confirmation threshold (`numConfirmationsRequired`) before execution.
*   **Impact:** Any user on the blockchain can call `executeTransaction(transactionId)` immediately after a transaction is submitted, completely bypassing the signature/confirmation requirements and stealing or transferring the contract's ether to the destination address.
*   **Fix:** Add a check to verify that the transaction is indeed confirmed by the owners before executing it:
    ```solidity
    function executeTransaction(uint _transactionId) public payable {
        require(_transactionId < transactions.length, "Invalid Transaction Id");
        require(!transactions[_transactionId].executed, "Transaction is already executed");
        require(isTransactionConfirmed(_transactionId), "Transaction is not yet confirmed by owners"); // <-- CRITICAL ADDITION
        
        transactions[_transactionId].executed = true; // Set status before interaction to prevent reentrancy
        (bool success, ) = transactions[_transactionId].to.call{value: transactions[_transactionId].value}("");
        require(success, "Transaction Execution Failed");
        emit TransactionExecuted(_transactionId);
    }
    ```

### 🚨 2. EventOrganisation.sol: Permanent Lock-up of Funds (Critical Design Flaw)
*   **Vulnerability:** The `EventContract` in [EventOrganisation.sol](file:///c:/Users/ANIK/Desktop/Solidity/EventOrganisation.sol) collects ether when tickets are purchased via `buyTicket()`. However, the contract **does not feature any withdrawal function** or mechanism for organizers (or the contract owner) to retrieve the collected ether.
*   **Impact:** All funds sent to buy tickets are permanently locked inside the contract.
*   **Fix:** Add a withdrawal function that allows event organizers to withdraw the proceeds for their specific events:
    ```solidity
    mapping(address => uint) public organizerBalances;

    function buyTicket(uint id, uint quantity) external payable {
        // ... existing validation
        _event.ticketRemain -= quantity;
        tickets[msg.sender][id] += quantity;
        organizerBalances[_event.organizer] += msg.value; // Track organizer balance
    }

    function withdrawProceeds() external {
        uint amount = organizerBalances[msg.sender];
        require(amount > 0, "No balance to withdraw");
        organizerBalances[msg.sender] = 0;
        payable(msg.sender).transfer(amount);
    }
    ```

### 🚨 3. MultiSig.sol: Uninitialized State Variable in Constructor (Bug)
*   **Vulnerability:** In [MultiSig.sol:L40](file:///c:/Users/ANIK/Desktop/Solidity/MultiSig.sol#L40), the constructor validation check uses the state variable `numConfirmationsRequired` instead of the incoming parameter `_numConfirmationsRequired`:
    ```solidity
    require(_numConfirmationsRequired>0 && numConfirmationsRequired<=_owners.length,"Num of confirmations are not in sync with the number of owners");
    ```
    Since `numConfirmationsRequired` (the state variable) is not yet set, it defaults to `0`. The expression `0 <= _owners.length` will always evaluate to `true` (assuming owners length > 0), bypassing the check that ensures the input confirmation threshold is less than or equal to the owners count.
*   **Fix:** Change the variable in the require statement to the parameter:
    ```solidity
    require(_numConfirmationsRequired > 0 && _numConfirmationsRequired <= _owners.length, "Num of confirmations are not in sync with the number of owners");
    ```

### ⚠️ 4. Lottery.sol: Vulnerable Pseudo-Randomness (Security Risk)
*   **Vulnerability:** The function `random()` in [Lottery.sol](file:///c:/Users/ANIK/Desktop/Solidity/Lottery.sol#L25-L27) uses `keccak256(abi.encodePacked(block.prevrandao, block.timestamp, players.length))` to generate pseudo-random numbers.
*   **Impact:** Block variables like `block.prevrandao` and `block.timestamp` are predictable and can be manipulated by validators/miners to win the lottery.
*   **Fix:** For secure random numbers on-chain, integrate a decentralized oracle solution such as **Chainlink VRF** (Verifiable Random Function).

### ⚠️ 5. CrowdFunding.sol: Checks-Effects-Interactions Violation (Reentrancy Risk)
*   **Vulnerability:** In [CrowdFunding.sol](file:///c:/Users/ANIK/Desktop/Solidity/CrowdFunding.sol), both `refund()` and `makePayment()` transfer ether *before* updating state:
    *   `refund()` calls `user.transfer(...)` before setting `contributors[msg.sender] = 0`.
    *   `makePayment()` calls `recipient.transfer(...)` before setting `thisRequest.completed = true`.
*   **Impact:** If the recipient of the transfer is a contract and the gas limits/EVM behavior allow, this can result in a reentrancy attack, draining the contract.
*   **Fix:** Strictly follow the Checks-Effects-Interactions pattern: update state variables *before* performing external transfers.

---

## 🚀 Compilation & Deployment Guide

### Using Hardhat/Foundry (Local Environment)
1. **Initialize a Project:**
   ```bash
   npm init -y
   npm install --save-dev hardhat
   npx hardhat init
   ```
2. **Compile Contracts:**
   Place the `.sol` files in the `contracts/` directory and run:
   ```bash
   npx hardhat compile
   ```
3. **Deploy:**
   Create a script in `scripts/deploy.js` and run:
   ```bash
   npx hardhat run scripts/deploy.js --network <network-name>
   ```

### Using Remix IDE
1. Open [Remix IDE](https://remix.ethereum.org).
2. Create files corresponding to each contract name and paste the contract code.
3. Select the appropriate compiler version (e.g., `0.8.20` for MultiSig, or `0.8.0` for broad compatibility).
4. Compile and deploy using the **Remix VM** or **Injected Provider (Metamask)**.
