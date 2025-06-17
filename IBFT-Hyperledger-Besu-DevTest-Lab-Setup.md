# 🏗️ IBFT Hyperledger Besu DevTest Lab Setup

This page walks through how we scaffolded and locked-down an IBFT‐consensus Hyperledger Besu network in Azure DevTest Labs—versioning everything alongside our Bicep templates and wiring it into CI.

---

## 📋 Overview

We’ll cover:

1. **Generating four validator keypairs & addresses**  
2. **Creating the `chainConfig.json` descriptor**  
3. **Running `besu operator generate-blockchain-config`** to emit:
   - `genesis.json` (with RLP-encoded `extraData`)
   - per-validator `nodekey-*.key` files  
4. **Cleaning up the `genesis/` folder**  
5. **Committing & wiring** the files into our DevTest Lab Bicep and install script  

---

## 🔧 Prerequisites

- **Besu CLI** v25+ installed and on your `PATH`  
- **Node.js** & **npm** (for our helper scripts)  
- **ethers** library:  
  ```bash
  npm install ethers
