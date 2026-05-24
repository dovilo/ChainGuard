# 🛡️ ChainGuard — AI Smart Contract Security Auditor

> Next-generation AI-powered security auditing for smart contracts across all major blockchains.

![ChainGuard](https://img.shields.io/badge/ChainGuard-v1.0-red?style=for-the-badge&logo=shield)
![License](https://img.shields.io/badge/License-MIT-orange?style=for-the-badge)

## ✨ Features

- **Real-time Vulnerability Scanning** — Continuous monitoring and instant detection of critical security flaws
- **AI-Powered Code Analysis** — Deep semantic analysis with severity scoring powered by advanced language models
- **Exploit Simulation Engine** — Simulates attack vectors to validate vulnerability severity before deployment
- **Gas Optimization** — Identifies inefficient patterns and suggests cost-saving optimizations
- **Multi-Chain Support** — Solidity (Ethereum), Rust/Move (Aptos/Sui/Solana), Vyper, and more
- **Interactive Audit Reports** — Expandable findings with code snippets, fix suggestions, and CVSS scores
- **Security Score Gauge** — Animated overall security rating with detailed breakdown
- **Threat Intelligence Feed** — Real-time updates on new attack patterns and vulnerability disclosures

## 🚀 Getting Started

Simply open `index.html` in any modern browser. No build step, no server required.

```bash
# Clone and open
git clone <repo-url>
cd ChainGuard
open index.html
```

## 🎯 Live Demo

The app includes an **interactive audit demo** — paste your smart contract code into the textarea and watch the AI-powered scanning animation identify vulnerabilities in real-time.

## 🏗️ Tech Stack

- Pure HTML5 / CSS3 / Vanilla JavaScript
- Google Fonts (Inter, JetBrains Mono)
- No frameworks, no build tools, zero dependencies
- Matrix-style code rain animation (Canvas API)
- SVG-based security score gauge
- CSS Grid/Flexbox responsive layout

## 🔒 Supported Vulnerability Types

| Category | Examples |
|----------|----------|
| Reentrancy | Cross-function, cross-contract, read-only |
| Access Control | Missing modifiers, privilege escalation |
| Arithmetic | Integer overflow/underflow, unchecked returns |
| Logic Errors | Front-running, timestamp dependence |
| Gas Issues | Unbounded loops, storage optimization |
| Oracle Manipulation | Price feed attacks, flash loan vectors |

## 🤖 About

ChainGuard was developed with the assistance of **MiMo v2.5-pro** by Nous Research, a state-of-the-art reasoning model that helped architect the security analysis engine, design the UI/UX patterns, and implement the vulnerability detection heuristics.

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <strong>ChainGuard</strong> — Securing the decentralized future, one contract at a time. 🛡️
</p>
