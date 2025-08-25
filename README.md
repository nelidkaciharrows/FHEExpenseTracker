# FHE Expense Tracker (Zama FHEVM)

A minimal, privacy‑preserving expense tracker built on **Zama’s FHEVM**. Users submit **encrypted expenses** (cents, `euint64`), the smart contract securely **accumulates** totals per user, and the UI lets each user **privately decrypt** their own total via EIP‑712.

> **Network:** Sepolia
> **Contract:** `0xAf8E51925D4d994856B1B081185516caF03ecf13`

---

## ✨ Features

* **Add Encrypted Expense** — encrypts the amount on the client (Relayer SDK) and calls `submitExpense(...)`.
* **Show My Total** — fetches the handle via `getMyTotalHandle()` and decrypts it locally with **`userDecrypt`** (EIP‑712 signature).
* **Official SDK only** — uses `@zama-fhe/relayer-sdk` (`initSDK`, `createInstance`, `createEncryptedInput`, `userDecrypt`).
* **Tiny UI** — two buttons, console logs for every step.

---

## 🧱 Contract (overview)

* **Libs:** `@fhevm/solidity/lib/FHE.sol` with `euint64`.
* **Core API**

  * `submitExpense(externalEuint64 amountExt, bytes proof) → euint64 newTotal`
  * `getMyTotalHandle() → bytes32` (ciphertext handle for the caller)
* **ACL:** uses `FHE.allowThis(total)` and `FHE.allow(total, msg.sender)` so the contract can keep updating the ciphertext and the caller can decrypt.

---

## 🗂 Project Structure

```
frontend/
  public/
    index.html     # the UI (vanilla HTML + Ethers v6 + Zama Relayer SDK)
server.js          # your static server
```

---

## ⚙️ Prerequisites

* **Node.js** v18+
* **MetaMask** (desktop browser)
* **Sepolia ETH** for gas

---

## 🚀 Installation & Run

1. **Clone or download** the repository (see Download section below).
2. Ensure `frontend/public/index.html` and `server.js` are in place.
3. Start the server:

```bash
node server.js
```

4. Open the printed URL (e.g. `http://localhost:3000`) in a desktop browser.

> The page will prompt MetaMask to switch to **Sepolia** and will initialize **Relayer SDK**.

---

## 🧭 Usage

1. Click **Connect Wallet**.
2. Enter an amount **in cents** (e.g. `2599` for \$25.99).
3. Click **Add Expense** — wait for the tx to confirm.
4. Click **Show My Total** — sign the EIP‑712 message to privately decrypt your current total.

All steps log details to **DevTools → Console** (handles, proof length, tx hash, decrypt output).

---

## 🔧 Configuration

If you redeploy or use a different network, edit constants in `frontend/public/index.html`:

* `CONTRACT_ADDRESS` — your FHE Expense Tracker address.
* `KMS_ADDRESS` — network KMS contract (Sepolia default is already set).
* `RELAYER_URL` and `GATEWAY_URL` — Zama endpoints (Sepolia defaults included).

> Tip: you can move these to a small config script or inject via your `server.js` if desired.

---

## 🧪 Troubleshooting

* **MetaMask not found** – install MetaMask and reload.
* **Wrong network** – the UI will prompt a switch to Sepolia.
* **KMS/Contract not found** – check addresses in `index.html` and that you’re on Sepolia.
* **UserDecrypt fails** – ensure you used **Show My Total** (private decrypt) and signed the EIP‑712 request; check console logs for the returned map/array.
* **Stuck state** – refresh the page to regenerate ephemeral keys.

---

## 🧰 Tech Stack

* **Zama Relayer SDK** (CDN `0.1.2`): `initSDK`, `createInstance`, `createEncryptedInput`, `userDecrypt`
* **Ethers v6**
* **Vanilla HTML/CSS/JS**

---

## 🔗 Download

* **ZIP (main branch):** replace with your repo path →
  `https://github.com/<your-username>/<your-repo>/archive/refs/heads/main.zip`
* **Latest release (recommended):**
  `https://github.com/<your-username>/<your-repo>/releases/latest`

> After cloning or downloading, run `node server.js` and open the app.

---

## 📜 License

MIT — feel free to reuse and adapt.
