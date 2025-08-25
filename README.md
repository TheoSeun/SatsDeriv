

# sBTC-BitDeriv

## Overview

**sBTC-BitDeriv** is a Clarity smart contract that implements a decentralized options trading platform using synthetic Bitcoin (sBTC). It allows users to create, buy, and exercise CALL and PUT options on BTC with custom strike prices, premiums, and expiry times. The contract includes an internal BTC balance ledger and integrates price feeds via an oracle.

## ✨ Features

* ✅ **Options Creation**: Users can create CALL or PUT options by locking BTC (for CALLs) or providing strike coverage (for PUTs).
* ✅ **Option Purchase & Exercise**: Buyers can exercise options before expiry based on type:

  * **CALL**: Buy BTC at the strike price.
  * **PUT**: Sell BTC at the strike price.
* ✅ **BTC Ledger**: Internal BTC ledger managed with secure deposit and withdrawal mechanisms.
* ✅ **Oracle Support**: Contract owner can set and update the BTC price.
* ✅ **Access Control**: Restricted functions like oracle price updates are secured via contract ownership checks.
* ✅ **Tracking & Auditing**: Track user-created and purchased options through a `UserOptions` map.

## 🔐 Option Types

* **CALL (`u1`)**: Gives the buyer the right to buy BTC at the strike price.
* **PUT (`u2`)**: Gives the buyer the right to sell BTC at the strike price.

## 💡 Usage

### 🔸 Deposit BTC

```clarity
(deposit-btc amount)
```

Increases sender's internal BTC balance.

### 🔸 Withdraw BTC

```clarity
(withdraw-btc amount)
```

Withdraws BTC from sender's internal balance if sufficient.

### 🔸 Create Option

```clarity
(create-option option-type strike-price premium expiry btc-amount)
```

Creates a CALL or PUT option, locking BTC if it's a CALL. The option is stored with a unique ID.

### 🔸 Exercise Option

```clarity
(exercise-option option-id)
```

Exercises a valid, unexpired, and unexecuted option. Transfers BTC and STX accordingly.

### 🔸 Set Oracle Price (Owner only)

```clarity
(set-btc-price price)
```

Sets the BTC price. Only the contract owner can call this.

### 🔸 View Functions

* `get-option option-id` – Get option details.
* `get-btc-balance principal` – View BTC balance.
* `get-user-options principal` – View created and purchased options by a user.
* `get-btc-price` – Get current BTC price from oracle.

## ⚠️ Errors

| Error Code | Description              |
| ---------- | ------------------------ |
| `u1`       | Option expired           |
| `u2`       | Invalid amount           |
| `u3`       | Unauthorized access      |
| `u4`       | Option not found         |
| `u5`       | Insufficient BTC balance |
| `u6`       | Option already executed  |
| `u7`       | Invalid price            |
| `u8`       | Option is not active     |

## 🧱 Data Structures

### BTCBalances

```clarity
{ holder: principal } => { balance: uint }
```

Tracks BTC balances per user.

### Options

```clarity
{ option-id: uint } => {
    creator: principal,
    buyer: (optional principal),
    option-type: uint,
    strike-price: uint,
    premium: uint,
    expiry: uint,
    btc-amount: uint,
    is-active: bool,
    is-executed: bool,
    creation-height: uint
}
```

Stores full data of each option.

### UserOptions

```clarity
{ user: principal } => {
    created: (list 20 uint),
    purchased: (list 20 uint)
}
```

Tracks which options a user has created or purchased.
