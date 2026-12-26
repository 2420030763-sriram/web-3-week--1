# Experiment 1: Compare Web 1.0, Web 2.0 and Web3 Architectures

## Aim

To compare the three web architectures by building and running a small working example of each.

## The Basic Idea

| Web | Everyday Comparison | What You Can Do | Architecture Flow |
| :--- | :--- | :--- | :--- |
| **Web 1.0** | A printed notice board | Read | Browser → Web Server → Static HTML files |
| **Web 2.0** | A board run by a company, where anyone can pin notes | Read and write | Browser → Web Server → Application Logic → Database |
| **Web3** | A public register that many people keep copies of | Read, write and prove it was you | Browser + Wallet → RPC Node → Smart Contract → Blockchain |

## Tools Used

| Tool | Status / Version in This Environment | Purpose |
| :--- | :--- | :--- |
| **Node.js 20 or 22 LTS and npm** | Node.js `v22.20.0`, npm `10.9.3` | Runs Hardhat and Ethers.js for local smart contract compilation & deployment |
| **Python 3.9 or later** | Python `3.11.9`, Flask `3.1.3` | Runs Web 1.0 static server and Web 2.0 Flask + SQLite app |
| **Git** | Git `2.50.1.windows.1` | Version control and GitHub repository upload |
| **Visual Studio Code + Solidity extension (Nomic Foundation)** | VS Code `1.144.0` + `nomicfoundation.hardhat-solidity` `v0.9.3` | Solidity syntax highlighting, compilation diagnostics, and Hardhat integration |
| **MetaMask browser extension** | Browser setup required (optional for local VM) | Used for signing real wallet transactions when connecting to public testnets or local RPC nodes |
| **IPFS Desktop or Kubo** | Optional (not installed locally) | Decentralized off-chain storage for large files referenced by Web3 apps |

---

## Part A: Web 1.0 (Static Notice Board)

**File:** `web1/index.html`

```html
<h1>Notice Board</h1>
<p>Welcome. Only the site owner can edit this page.</p>
```

**Run:**

```bash
cd web1
python -m http.server
```

Open `http://localhost:8000` in your browser.

**Output:** (`output/web1_output.txt`)

```text
=== Web 1.0 Output (http://localhost:8000) ===
Status: 200 OK

<h1>Notice Board</h1>
<p>Welcome. Only the site owner can edit this page.</p>
```

![Web 1.0 Notice Board](screenshots/web1_output.png)

**What to notice:** Visitors can only read the page; they cannot add anything. To change the page, the owner must edit `index.html`.

---

## Part B: Web 2.0 (Dynamic Flask + SQLite Message Board)

**Files:** `web2/app.py`, `web2/requirements.txt`

```python
import sqlite3
from flask import Flask, request
from markupsafe import escape

app = Flask(__name__)
db = sqlite3.connect("msg.db", check_same_thread=False)
db.execute("CREATE TABLE IF NOT EXISTS msg(text TEXT)")


@app.route("/", methods=["GET", "POST"])
def home():
    if request.method == "POST":
        db.execute("INSERT INTO msg VALUES (?)", (request.form["text"],))
        db.commit()
    items = "".join(f"<li>{escape(r[0])}</li>" for r in db.execute("SELECT text FROM msg"))
    return f"<form method='post'><input name='text'><button>Post</button></form><ul>{items}</ul>"


if __name__ == "__main__":
    app.run()
```

**Run:**

```bash
cd web2
python -m pip install -r requirements.txt
python app.py
```

Open `http://localhost:5000`, post two messages, stop the server (`Ctrl + C`), restart `python app.py`, and refresh.

**Output:** (`output/web2_output.txt`)

```text
=== Web 2.0 Output (http://localhost:5000) ===
POST #1 Status: 200
POST #2 Status: 200
Body after POST #2:
<form method='post'><input name='text'><button>Post</button></form><ul><li>Hello Web2</li><li>SQLite keeps messages after restart</li></ul>

--- After server stop & restart ---
GET Status: 200
Body after restart:
<form method='post'><input name='text'><button>Post</button></form><ul><li>Hello Web2</li><li>SQLite keeps messages after restart</li></ul>
```

![Web 2.0 Flask Message Board](screenshots/web2_output.png)

**What to notice:** Messages persist across server restarts because they are stored in the central SQLite database (`msg.db`).

---

## Part C: Web 3.0 (Solidity `MessageBoard` Smart Contract)

**Files:** `web3/contracts/MessageBoard.sol`, `web3/hardhat.config.js`, `web3/scripts/deploy_and_test.js`, `web3/package.json`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract MessageBoard {
    struct Message { address sender; string text; }
    Message[] public messages;

    function post(string calldata text) external {
        messages.push(Message(msg.sender, text));
    }
}
```

### Run Locally with Hardhat + Ethers.js (Node.js 22 LTS)

```bash
cd web3
npm install
npm run compile
npm run demo
```

*(On Windows PowerShell if script execution policy blocks `npm`, use `npm.cmd` and `npx.cmd`.)*

### Output (`output/web3_output.txt`)

```text
=== Web 3.0 Experiment: MessageBoard Smart Contract ===
Network: Hardhat local EVM (simulates Remix VM)
Account 1: 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
Account 2: 0x70997970C51812dc3A010C7d01b50e0d17dc79C8

[Deploy] Contract deployed at: 0x5FbDB2315678afecb367f032d93F642f64180aa3
[Deploy] Transaction hash:     0xc9119394bcede379d65ad48ab5b67de12abfa7c94b745422bdd93311073ec0fa

[Post #0] Account 1 posted: "Hello Web3"
          Tx hash:  0x469994d17d8d6c510a2e40face8253ab9ab3158325e700c767487d3af235f030
          Gas used: 89467
[Read #0] 0:address: sender 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
          1:string:  text Hello Web3

[Post #1] Account 2 posted: "Second message from Account 2"
          Tx hash:  0xea535f9b2c1749b9d06530002b05cab719d1e4407850c10e588609d29b3f957b
          Gas used: 72595
[Read #1] 0:address: sender 0x70997970C51812dc3A010C7d01b50e0d17dc79C8
          1:string:  text Second message from Account 2

[Verify] Different senders: true
[Verify] Message #0 sender matches Account 1: true
[Verify] Message #1 sender matches Account 2: true
[Verify] Account 1 balance after tx: 9999.998938630195890895 ETH
[Verify] Account 2 balance after tx: 9999.999878639692414575 ETH
[Verify] Has edit/delete function: false
```

### Also Runnable in Remix IDE

1. Open [https://remix.ethereum.org](https://remix.ethereum.org).
2. Create `MessageBoard.sol` and paste the Solidity contract above.
3. Compile in the **Solidity Compiler** tab.
4. In **Deploy & Run Transactions**, select **Remix VM**, deploy `MessageBoard`.
5. Call `post("Hello Web3")` from Account 1, then call `messages(0)`.
6. Switch to Account 2, post another message, and call `messages(1)` to see the different sender address.

**What to notice:** Each message is stored with `msg.sender` (the sender's address), gas is consumed on writes, and the contract provides no edit or delete function. Both Remix VM and Hardhat's local EVM simulate a blockchain for testing without real funds.

---

## Comparison

| Parameter | Web 1.0 | Web 2.0 | Web3 |
| :--- | :--- | :--- | :--- |
| **Content** | Static | Dynamic | Dynamic |
| **Data storage** | Server files | Central database | Blockchain, often with IPFS for large files |
| **Backend logic** | Little or none | Application server | Smart contracts |
| **Identity** | Usually anonymous | Password or OAuth | Wallet and digital signature |
| **Control** | Site owner | Platform company | Distributed, though admin keys may exist |
| **Speed** | Fast | Fast, scales well | Slower, waits for confirmation |
| **Cost to write** | Not applicable | Usually free to the user | Gas fee |
| **Examples** | Early personal sites | YouTube, Facebook | Uniswap, ENS |

---

## Repository Structure

```text
.
├── .gitignore
├── README.md
├── web1/
│   └── index.html
├── web2/
│   ├── app.py
│   └── requirements.txt
├── web3/
│   ├── contracts/
│   │   └── MessageBoard.sol
│   ├── scripts/
│   │   └── deploy_and_test.js
│   ├── hardhat.config.js
│   └── package.json
├── output/
│   ├── web1_output.txt
│   ├── web2_output.txt
│   └── web3_output.txt
└── screenshots/
    ├── web1_output.png
    └── web2_output.png
```
