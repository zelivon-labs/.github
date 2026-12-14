<div align="center">

<img src="./zelivon-logo.png" alt="Zelivon Labs" width="180" />

# Zelivon Labs

**Independent AI & Edge Systems Engineering Studio**  
*Founded & Solely Owned by [Asutosh Mishra](https://github.com/AsutoshMishra-Engineer)*

[![Contact](https://img.shields.io/badge/Contact-zelivonlabs%40gmail.com-0d9488?style=flat-square&logo=gmail&logoColor=white)](mailto:zelivonlabs@gmail.com)
[![GitHub Org](https://img.shields.io/badge/GitHub-zelivon--labs-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/zelivon-labs)
[![Architecture](https://img.shields.io/badge/Architecture-Edge--First%20%26%20Zero--Trust-1d4ed8?style=flat-square)](#engineering-standards)

</div>

---

## About Zelivon Labs

**Zelivon Labs** is an independent product and research studio building practical, zero-trust software engineered for real-world hardware, low-bandwidth networks, and near-zero infrastructure cost.

Every product under Zelivon Labs originates from a single engineering thesis: **deterministic safety and strict secret isolation come before generative AI.**

---

## Product Divisions

| Product | Division | What It Delivers | Key Engineering Proof | Live / Source |
| :--- | :--- | :--- | :--- | :--- |
| **Swasth AI** | Public Health & Clinical Triage | Trilingual (Odia, Hindi, English) voice & multimodal medical triage PWA with prescription OCR and 1-tap 108 SOS | `0ms` emergency safety breaker · `<3s` target latency · `₹0.04/consult` architecture · `141/141` tests passing | [Live App](https://swasth-ai.pages.dev) · [Repository](https://github.com/zelivon-labs/SWASTH-AI-) |
| **TeamSpace** | Zero-Trust Collaboration | Real-time team chat, signed private drive, 6-state task lifecycle, leader attendance audits, AI studio & native Android APK | Column-hardened PostgreSQL RLS · Zero client secrets · Web Push (VAPID) + Android FCM | [Live App](https://teamspace204.working-ai.workers.dev) · [Repository](https://github.com/zelivon-labs/Team-Space) |
| **Tiny Brain** | Core AI & Edge Research | Deterministic-first hybrid AI combining a `6.05M`-param PyTorch Transformer, `21,429` Q&A pairs, code/math tools & 12-domain Edge RAG | `~352.7 MB` steady RAM footprint · Zero external paid API keys required for core operation | [Live App](https://tiny-brain.working-ai.workers.dev) · [Repository](https://github.com/zelivon-labs/Tiny-Brain) |

---

## Engineering Standards

1. **Zero Client-Side Secrets** — API keys and service credentials remain strictly in server/edge KMS (Cloudflare Secrets); client bundles ship zero private keys.
2. **Deterministic Safety Before Generation** — Hardcoded medical red-flag rules and sandboxed AST evaluators execute before any generative model is invoked.
3. **Edge-First & Offline Resilience** — Built to run reliably on everyday phones, 2G/3G cellular links, and modest CPU/RAM budgets using Service Workers, canvas downscaling, and Cloudflare V8 edge isolates.

---

## Governance & Contact

* **Parent Organization**: [Zelivon Labs (`github.com/zelivon-labs`)](https://github.com/zelivon-labs)
* **Founder & Sole Owner**: [Asutosh Mishra (`@AsutoshMishra-Engineer`)](https://github.com/AsutoshMishra-Engineer)
* **Official Contact**: [zelivonlabs@gmail.com](mailto:zelivonlabs@gmail.com)

> *Copyright © 2026 Zelivon Labs. All rights reserved.*
