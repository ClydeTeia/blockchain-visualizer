# Blockchain Visualizer

A reactive web application that demonstrates the internal mechanics of a blockchain. This tool visualizes how blocks are mined using Proof-of-Work, how they are cryptographically linked, and how tampering with data breaks the chain of trust.

Built with **Vue 3**, **TypeScript**, and **Vite**.

![Project Screenshot](public\app-preview.png)
*(Note: Add a screenshot of your running app to the public folder and name it screenshot.png)*

## 🚀 Features

* **Real-time Blockchain Visualization:** See blocks linked together by hashes.
* **Proof-of-Work Mining:** Visual representation of the mining process (finding the Nonce) with adjustable difficulty levels.
* **Tampering Demonstration:** Edit any block's data to see how it invalidates the specific block and breaks the subsequent chain.
* **Cryptographic Hashing:** Uses SHA-256 (via `crypto-js`) to calculate hashes in real-time.
* **Responsive Design:** Mobile-first UI with animations.

## 🛠️ Tech Stack

* **Framework:** Vue.js 3 (Composition API)
* **Language:** TypeScript
* **Build Tool:** Vite
* **Cryptography:** crypto-js

## 📦 How to Run Locally

This project uses `pnpm` for package management. Follow these steps to get the project running on your machine:

1.  **Clone or Download** this repository.
2.  Open the project folder in your terminal.
3.  **Install dependencies:**


    ```bash
    pnpm install
    ```
4.  **Start the development server:**
    ```bash
    pnpm run dev
    ```
5.  Open your browser and navigate to the local URL provided (usually `http://localhost:5173`).

## 📚 How to Use

1.  **Add a Block:** Enter some data (e.g., "Transaction: $500") and click **"Add Block"**.
2.  **Watch Mining:** Observe the "Nonce" rolling as the system searches for a hash that matches the current difficulty (leading zeros).
3.  **Change Difficulty:** Use the dropdown to increase difficulty. Higher levels require more time and CPU power to mine.
4.  **Break the Chain:** Go back to a previous block and change the data.
    * You will see the block turn **Red** (Invalid Hash).
    * All following blocks will turn **Red** (Broken Link), demonstrating the immutable nature of the blockchain.

---
*Created for Week 2 Assignment - Cryptography & Blockchain*