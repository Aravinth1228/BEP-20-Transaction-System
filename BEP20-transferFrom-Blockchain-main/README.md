# ⚡ Custom BEP-20 Token Smart Contract

This repository contains a fully functional and customizable **BEP-20 token** implementation built with Solidity and OpenZeppelin. It’s ideal for learning, prototyping, or launching your own cryptocurrency project on the **BNB Smart Chain (BSC)**.

---

## 📦 Features

- ✅ Standard BEP-20 compliance (ERC-20 compatible on BSC)  
- 🔐 Secure implementation via OpenZeppelin (v5.3.0)  
- 🔁 Includes `transfer`, `approve`, `transferFrom`, `mint`, `burn`  
- 🧱 Easily extendable for custom logic  
- 🛡 Uses Solidity 0.8.20+ with safe math and typed errors  

---

## 🧾 Contract Summary

This contract is based on the OpenZeppelin ERC-20 template (compatible with BEP-20). You can inherit this base and call `_mint()` in your constructor or deployment script to create your token supply.

### Key Functionalities

| Function            | Purpose                                           |
|---------------------|---------------------------------------------------|
| `name()`            | Token name                                        |
| `symbol()`          | Token symbol (short name)                         |
| `decimals()`        | Returns decimals (commonly 18, can be customized) |
| `totalSupply()`     | Total number of tokens minted (minus burned)      |
| `balanceOf()`       | Get balance of any wallet address                 |
| `transfer()`        | Send tokens to another address                    |
| `approve()`         | Allow another address to spend on your behalf     |
| `transferFrom()`    | Transfer using allowance set by `approve()`       |
| `mint()`            | Create new tokens (onlyOwner)                     |
| `burn()`            | Destroy tokens from a wallet                      |

---

## 🧱 Folder Structure

```bash
bep20-token/
│── contracts/
│   └── ShyamlateCoin.sol   # BEP-20 smart contract
│── scripts/
│   └── deploy.js           # Deployment script (Hardhat/Remix)
│── test/
│   └── token.test.js       # Unit tests
│── README.md               # Project documentation
│── package.json            # Dependencies & scripts
