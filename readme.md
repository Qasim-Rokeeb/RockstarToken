
# 🎸 RockstarToken (ROCK)

A standard ERC-20–style token deployed and verified on **Base Sepolia Testnet**.  
The `RockstarToken` is a fixed-supply token with standard transfer and approval mechanics. It involves a token supply of 1,000,000 ROCK. 

---

## 🔗 Deployed Contract

- **Address:** [`0x93E6EB6c6bEdF4c442A2571F7fd0c0D367FEA705`](https://sepolia.basescan.org/address/0x93E6EB6c6bEdF4c442A2571F7fd0c0D367FEA705)
- **Network:** Base Sepolia Testnet
- **Status:** ✅ Verified on BaseScan
- **License:** MIT

---

## 📜 Token Details

| Property       | Value |
|----------------|-------|
| **Name**       | Rockstar |
| **Symbol**     | ROCK |
| **Decimals**   | 18 |
| **Total Supply** | 1,000,000 ROCK (minted at deployment) |

---

## 🛠️ Functions Overview

| Function | Description |
|----------|-------------|
| `transfer(address _to, uint256 _value)` | Transfer ROCK tokens to another address |
| `approve(address _spender, uint256 _value)` | Approve an address to spend your tokens |
| `transferFrom(address _from, address _to, uint256 _value)` | Transfer tokens on behalf of another address |
| `balanceOf(address)` | View the token balance of an address |
| `allowance(address owner, address spender)` | View the remaining allowance |

---

## 🧪 Example Interaction

```solidity
// Transfer tokens
rockstarToken.transfer(0xRecipientAddress, 100 * 10**18);

// Approve tokens for another address to spend
rockstarToken.approve(0xSpenderAddress, 50 * 10**18);

// Transfer tokens from another account (if approved)
rockstarToken.transferFrom(0xOwnerAddress, 0xRecipientAddress, 25 * 10**18);
````

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

```
