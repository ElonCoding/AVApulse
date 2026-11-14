# AVApulse: Confidential Payroll Protocol on Avalanche Fuji

> **Submission Notice**: I have submitted this README in my project, and this README is going to be submitted. Here are the assets I have given you.

<div align="center">
  <img src="assets/AVApulse Avalanche Logo.png" alt="AVApulse Logo" width="480" />
  <p><em>Privacy-preserving corporate payroll, encrypted salary streaming, and cryptographically verified auditor disclosure on Avalanche C-Chain.</em></p>
</div>

---

## 📦 Assets Provided in this Submission

All production assets and media resources included with this project submission are located in [`assets/`](assets/):

| Asset Name | Path | Description |
| :--- | :--- | :--- |
| **Primary Project Emblem** | [`assets/AVApulse Avalanche Logo.png`](assets/AVApulse%20Avalanche%20Logo.png) | Official high-resolution AVApulse emblem on Avalanche styling |
| **Neon Avalanche Pulse (Main)** | [`assets/Neon Avalanche Pulse Logo.png`](assets/Neon%20Avalanche%20Pulse%20Logo.png) | 4K neon-accented identity graphic for hero presentations |
| **Neon Avalanche Pulse (Alt)** | [`assets/Neon Avalanche Pulse Logo (1).png`](assets/Neon%20Avalanche%20Pulse%20Logo%20(1).png) | Optimized variant for dark UI headers and promotional cards |

---

## ⚡ Executive Summary

Public blockchains suffer from the **Public Compensation Paradox**: while decentralized ledgers offer frictionless global settlement, transparent transaction records broadcast exact employee salaries, executive bonuses, and contractor rates to the world.

**AVApulse** eliminates this trade-off by combining:
1. **ERC-7984 Confidential Token Standard**: Wraps standard ERC-20 collateral (such as USDC) into encrypted scalar balances.
2. **Avalanche Native ACL Compute Engine (`AvalancheNoxCompute`)**: Implements cryptographic access-control lists directly on Avalanche Fuji (Chain ID 43113), managing transient encryption handles and public/private decryption rights.
3. **Decoupled Payroll Architecture (`PayrollManager v3`)**: Records encrypted payment handles on-chain for tamper-proof corporate accounting while granting selective, read-only auditing rights to certified third parties without compromising employee privacy.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Client ["Client Layer (React 19 + Vite dApp)"]
        Employer["🏢 Employer Portal"]
        Employee["👤 Employee Portal"]
        Auditor["🔍 Auditor Reviewer"]
        ClientCrypto["⚡ AvalancheHandleClient (Local Cipher & TEE Proofs)"]
    end

    subgraph AvalancheChain ["Avalanche Fuji (Chain ID: 43113)"]
        MockUSDC["💵 MockERC20 (mUSDC)<br/>0x968C...0038"]
        ConfPay["🛡️ ConfPayToken (ERC-7984)<br/>0x03D4...34Fa"]
        PayrollMgr["📋 PayrollManager (v3)<br/>0xC247...0635"]
        Compute["⚙️ AvalancheNoxCompute (ACL & Proofs)<br/>0xe049...D428"]
    end

    Employer -->|1. Wrap Collateral| ConfPay
    ConfPay -->|Escrow Collateral| MockUSDC
    Employer -->|2. Confidential Transfer| ConfPay
    Employer -->|3. Register Payment Handles| PayrollMgr
    Employee -->|4. Decrypt / Finalize Unwrap| ConfPay
    Auditor -->|5. Selective Audit Access| PayrollMgr
    ConfPay -.->|Verify ACL & Transient Allowance| Compute
    PayrollMgr -.->|Inspect Viewer Rights| Compute
    ClientCrypto <---> Client
```

---

## 🔄 Confidential Payroll Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Employer as 🏢 Employer
    participant ConfPay as 🛡️ ConfPayToken (ERC-7984)
    participant Payroll as 📋 PayrollManager (v3)
    participant Compute as ⚙️ AvalancheNoxCompute
    actor Employee as 👤 Employee
    actor Auditor as 🔍 Regulatory Auditor

    Note over Employer,ConfPay: Step 1: Collateral Wrapping
    Employer->>ConfPay: wrap(amount)
    ConfPay->>Compute: wrapAsPublicHandle()
    ConfPay-->>Employer: Encrypted CPAY Handle Issued

    Note over Employer,Payroll: Step 2: Confidential Batch Disbursement
    Employer->>ConfPay: confidentialTransfer(employee, encryptedHandle)
    ConfPay->>Compute: allowTransient() & transfer()
    Employer->>Payroll: recordPayments([employees], [handles])
    Payroll-->>Payroll: Register Payment Handles on Ledger

    Note over Employee,ConfPay: Step 3: Self-Service Decryption & Unwrap
    Employee->>ConfPay: unwrap(amount)
    ConfPay->>Compute: allowPublicDecryption(handle)
    Employee->>ConfPay: finalizeUnwrap(decryptionProof)
    ConfPay-->>Employee: Release Plaintext Mock USDC to Wallet

    Note over Employer,Auditor: Step 4: Selective Auditor Disclosure
    Employer->>Payroll: grantAuditorAccess(auditorAddress)
    Auditor->>Payroll: getPaymentHandles(employeeAddress)
    Auditor->>Compute: isViewer(handle, auditorAddress)
    Compute-->>Auditor: Verified View Decrypt Granted (Read-Only)
```

---

## 📜 Verified Live Deployments (Avalanche Fuji)

The protocol is actively deployed and verified on Avalanche Fuji (Testnet C-Chain, ID: `43113`):

| Contract | Address | Explorer Link | Function & Status |
| :--- | :--- | :--- | :--- |
| **MockERC20 (`mUSDC`)** | `0x968C84e7549020fF4dA1c6E2B0fc459f2ED90038` | [Snowtrace](https://testnet.snowtrace.io/address/0x968C84e7549020fF4dA1c6E2B0fc459f2ED90038) | Collateral token with public minting (`active`) |
| **ConfPayToken (`CPAY`)** | `0x03D47783137398bafF49B441dF063016984234Fa` | [Snowtrace](https://testnet.snowtrace.io/address/0x03D47783137398bafF49B441dF063016984234Fa) | ERC-7984 confidential wrapping engine (`active`) |
| **PayrollManager (`v3`)** | `0xC247661F01b9c5aFCe6C2CA0bcB8Fc6273680635` | [Snowtrace](https://testnet.snowtrace.io/address/0xC247661F01b9c5aFCe6C2CA0bcB8Fc6273680635) | Production registry & auditor access control (`active`) |
| **AvalancheNoxCompute** | `0xe0493eE9fE6513e5ddc3aa3Cc50845FD0591D428` | [Snowtrace](https://testnet.snowtrace.io/address/0xe0493eE9fE6513e5ddc3aa3Cc50845FD0591D428) | On-chain ACL, proof validator & TEE gateway interface |

> *Archival Note*: Previous versions `PayrollManager_v1` (`0x0fA9...`) and `v2` (`0x13A1...`) are deprecated due to cross-contract library caller scoping rules (`ARCH-CHANGE-001`). `v3` establishes direct caller proofs. Full deployment metadata is stored in [`deployments/avalanche-fuji.json`](deployments/avalanche-fuji.json).

---

## 🗄️ On-Chain State & Data Architecture

AVApulse enforces privacy at the data persistence layer. Plaintext values are never stored on Avalanche storage slots:

```
PayrollManager State
├── payToken                  → immutable IERC7984 reference
├── _employees                → address[] roster of registered workers
├── isEmployee                → mapping(address => bool)
├── _auditors                 → address[] approved compliance auditors
├── isAuditor                 → mapping(address => bool)
├── _paymentHandles           → mapping(address => euint256[])
└── _paidEmployees            → address[] payees for auditor batch traversal

AvalancheNoxCompute State
├── _allowed                  → mapping(bytes32 => mapping(address => bool))
├── _transientAllowed         → mapping(bytes32 => mapping(address => bool))
├── _viewers                  → mapping(bytes32 => mapping(address => bool))
├── _publiclyDecryptable      → mapping(bytes32 => bool)
└── _kmsPublicKey             → bytes public key for local cipher encapsulation
```

### Confidential Storage Design:
- **Encrypted Handles (`euint256` / `bytes32`)**: Salaries exist strictly as cryptographic handles referencing encrypted ciphertexts stored securely within the computation layer.
- **Zero-Knowledge View Keys**: Auditors are granted targeted decrypt keys for specific batch payment handles, preventing total fund exfiltration or exposure of other employee records.
- **Atomic Two-Phase Unwrap**: Unwrapping transfers require `allowPublicDecryption` followed by `finalizeUnwrap` with cryptographic proof verification.

---

## 💻 Tech Stack & Environment

- **Smart Contracts**: Solidity `0.8.35`, Hardhat, OpenZeppelin v5, `@iexec-nox/nox-confidential-contracts` (ERC-7984 standard).
- **Network**: Avalanche Fuji Testnet (Chain ID `43113`), EVM C-Chain.
- **Frontend**: React 19, Vite 8, Lucide React, Ethers.js v6, Tailwind CSS.
- **Off-Chain Cryptography**: Client-side Nox handle computation and proof packaging via `avalancheHandle.js`.

---

## 🚀 Quickstart & Reproduction Guide

### 1. Prerequisites
- **Node.js**: `v18.x` or higher
- **npm** or **pnpm**
- **MetaMask** connected to Avalanche Fuji Testnet
- Testnet AVAX from the [Avalanche Faucet](https://faucet.avax.network/)

### 2. Repository Setup
```bash
git clone https://github.com/ElonCoding/AVApulse.git
cd AVApulse/code

# Install smart contract dependencies
npm install

# Install dApp frontend dependencies
cd frontend
npm install
```

### 3. Environment Configuration
Copy the template in `code/`:
```bash
cp .env.example .env
```
Key configuration parameters:
```ini
FUJI_RPC_URL="https://api.avax-test.network/ext/bc/C/rpc"
PRIVATE_KEY="your-deployer-private-key"
MOCK_USDC_ADDRESS="0x968C84e7549020fF4dA1c6E2B0fc459f2ED90038"
CONFPAY_TOKEN_ADDRESS="0x03D47783137398bafF49B441dF063016984234Fa"
PAYROLL_MANAGER_ADDRESS="0xC247661F01b9c5aFCe6C2CA0bcB8Fc6273680635"
AVALANCHE_NOX_COMPUTE_ADDRESS="0xe0493eE9fE6513e5ddc3aa3Cc50845FD0591D428"
```

### 4. Automated Verification Suite
Run the 4-phase automated on-chain verification script against live Fuji testnet contracts:
```bash
cd code/frontend
node scripts/test-live.mjs
```

### 5. Launch the Local Application
```bash
cd code/frontend
npm run dev
```
Open your browser at `http://localhost:5173`. Switch between Employer, Employee, and Auditor interfaces using the role switcher.

---

## 📚 Technical Documentation Directory

For deeper architectural breakdowns and execution specs, inspect the [`docs/`](docs/) directory:
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): Deep dive into ERC-7984 wrapping mechanics and cryptographic ACL state.
- [`docs/DEPLOYMENT_GUIDE.md`](docs/DEPLOYMENT_GUIDE.md): Step-by-step reproduction and verification on Avalanche Fuji.
- [`docs/SECURITY_MODEL.md`](docs/SECURITY_MODEL.md): Threat vectors, access scopes, and TEE gateway isolation.
- [`docs/API_REFERENCE.md`](docs/API_REFERENCE.md): Full Solidity ABI and function signatures.

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for terms. Built with passion for Web3 financial privacy.
