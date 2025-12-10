# Blockchain for Secure Identity Management Using Hyperledger Indy and Aries Framework

This repository contains the implementation assets for my M.S. thesis project, **“Blockchain for Secure Identity Management Using Hyperledger Indy and Aries Framework.”**  
The goal is to build a practical, end-to-end **Self-Sovereign Identity (SSI)** prototype that demonstrates how **Decentralized Identifiers (DIDs)** and **Verifiable Credentials (VCs)** can replace traditional, centralized identity systems.

> ⚠️ **Note:** This is a **research prototype**, not a production-ready system. It is intended for learning, experimentation, and academic evaluation.

---

## 🌐 Overview

Traditional identity systems rely on centralized databases that are vulnerable to large-scale breaches, privacy leaks, and vendor lock-in.  
This project explores a decentralized alternative using:

- **Hyperledger Indy** as the underlying permissioned ledger  
- **Hyperledger Aries / Aries Cloud Agent Python (ACA-Py)** as the agent framework  
- **DIDComm** for secure messaging between agents  
- **Verifiable Credentials & Zero-Knowledge Proofs** for privacy-preserving authentication

The prototype models a simple SSI ecosystem with three main roles:

- **Issuer** – creates schemas & credential definitions, issues credentials  
- **Holder** – receives and stores credentials, presents proofs  
- **Verifier** – requests proofs and validates presentations against the ledger  

---

## ✨ Key Features

- **Indy ledger integration**  
  - Uses a VON / Indy network for DID registration, schema and credential definition publishing.

- **Multiple Aries agents (ACA-Py)**  
  - Separate agents for Issuer, Holder, and Verifier.  
  - Configurable via environment variables and Docker Compose.

- **Credential lifecycle**  
  - Onboarding (connection establishment)  
  - Schema & credential definition publishing  
  - Credential issuance  
  - Proof request & presentation (including selective disclosure / ZKPs)

- **Scripted workflows**  
  - Shell scripts to:
    - Bootstrap the ledger/network  
    - Start ACA-Py agents  
    - Publish schemas and credential definitions  
    - Issue credentials  
    - Request and verify proofs

- **UI / API integration (optional)**  
  - Simple web UI / API endpoints to trigger common flows (issue credential, present proof, check status).  
  - Useful for demos and evaluations without manually calling admin APIs.

---

## 🏗️ High-Level Architecture

1. **Ledger Layer – Hyperledger Indy**
   - Permissioned ledger used to store:
     - Public DIDs  
     - Schemas  
     - Credential definitions  

2. **Agent Layer – ACA-Py Agents**
   - One ACA-Py instance per logical role (e.g., `Issuer`, `Holder`, `Verifier`).
   - Each agent:
     - Has a wallet with DIDs and keys  
     - Talks to the ledger  
     - Communicates with other agents via DIDComm  

3. **Orchestration Layer – Docker & Scripts**
   - **Docker Compose** files define:
     - Indy / VON network  
     - Aries agents (with admin & HTTP ports)  
     - Optional UI / API container
   - Shell scripts handle:
     - Network bootstrap  
     - Agent initialization and registration  
     - Schema/cred-def creation  
     - Credential issuance and proof presentation

4. **Presentation Layer – UI / API (optional)**
   - Simple service (e.g., FastAPI / Flask / frontend UI) to:
     - Create invitations  
     - Accept connections  
     - Issue credentials  
     - Request / verify proofs  
   - Provides status updates and logs for demos.

---

## 🧰 Technology Stack

- **Blockchain / SSI**
  - Hyperledger Indy
  - VON Network (Indy-based test network)
  - Hyperledger Aries Cloud Agent Python (ACA-Py)
  - DIDComm, DIDs, Verifiable Credentials

- **Backend / Orchestration**
  - Docker & Docker Compose
  - Bash / shell scripts
  - Python (for any supporting services)

- **Optional UI / API**
  - FastAPI / Flask or similar (for demo endpoints)
  - Simple HTML/JS frontend (if included)

---

## 🚀 Getting Started (Conceptual)

> The exact commands may differ depending on how you structure your public/demo folder.  
> Adapt these steps to your actual script names and paths.

1. **Clone the repository**

   ```bash
   git clone https://github.com/ErebosTheos/Blockchain-for-Secure-Identity-Management-Using-Hyperledger-Indy-and-Aries-Framework.git
   cd Blockchain-for-Secure-Identity-Management-Using-Hyperledger-Indy-and-Aries-Framework
