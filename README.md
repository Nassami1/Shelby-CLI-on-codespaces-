
```markdown
# Shelby Protocol CLI Guide for GitHub Codespaces

This guide provides step-by-step instructions on how to install, configure, and use the Shelby Protocol CLI within a GitHub Codespaces environment.

## 📋 Prerequisites

Before starting, ensure your Codespace has Node.js and npm installed.

1. **Check Node.js version:**
   ```bash
   node -v
   npm -v

```

2. **Install Node.js (if missing):**
If the commands above do not return a version, run:
```bash
sudo apt update && sudo apt install nodejs npm

```



---

##  Installation & Initialization

### 1. Install the CLI

Install the Shelby CLI globally using npm:

```bash
npm i -g @shelby-protocol/cli

```

### 2. Initialize Shelby

Start the initialization process:

```bash
shelby init

```

### 3. Configuration Steps

Follow the interactive prompts in the terminal:

1. **Contexts:** Select `Yes` to set up standard contexts.
2. **API Key (Optional):**
3. https://docs.shelby.xyz/sdks/typescript/acquire-api-keys
* Go to the Shelby dashboard/site (as per your specific instructions).
* Generate an API Key.
* Paste it into the terminal.


3. **Account Name:** Enter a name for your account (e.g., `samimi3`).
4. **Signature Scheme:** Select the default (usually `ed25519`).
5. **Private Key:** Enter your **Aptos wallet private key** when prompted.

---

##  Funding Your Wallet

To perform operations, you need both Aptos tokens (for gas) and ShelbyUSD tokens.

1. Copy your wallet address from the CLI or your initial setup.
2. Visit the **Shelby CLI Faucet**: [https://docs.shelby.xyz/tools/cli](https://docs.shelby.xyz/tools/cli)
3. **Fund Account:**
* Paste your address and click **Fund** for **Aptos Tokens**.
* Paste your address and click **Fund** for **ShelbyUSD Tokens**.


4. **Verify Balance:**
Check if the tokens have arrived:
```bash
shelby account balance

```



---

##  File Operations

### 1. Create a Test File

Create a simple text file to test the upload feature:

```bash
echo "It’s weekend, go out there and touch some grass." > testfile.txt

```

### 2. Upload the File

Upload the file to the Shelby network.

* **Source:** `testfile.txt`
* **Destination (Blob):** `files/testfile.txt`
* **Expiration:** `tomorrow`
* **Flag:** `--assume-yes` (auto-confirm)

Run the following command:

```bash
shelby upload testfile.txt files/testfile.txt -e tomorrow --assume-yes

```

### 3. Verify Upload

Check your stored blobs to confirm the upload was successful:

```bash
shelby account blobs

```

### 4. Download the File

To download the file back to your Codespace:

> **Note:** In Codespaces, we save directly to the project folder, not a desktop path.

```bash
shelby download files/testfile.txt my_downloaded_file.txt

```

---

##  Verification

You can view your transaction history and account details on the Aptos Explorer:

* **Explorer URL:** [https://explorer.aptoslabs.com/](https://explorer.aptoslabs.com/)
* Search using your wallet address to see the interactions.
