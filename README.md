# Litecoin Quantum Exposure Survey

**An independent research project by PQCryptoLab**

**Status: Phase 0 — Research pre-registration draft v1.2.**  
**Research execution has not started. No blockchain data has been collected.**

---

## 1. Overview

The Litecoin Quantum Exposure Survey is an independent research initiative designed to measure and classify the potential exposure of Litecoin's transparent Unspent Transaction Output (UTXO) set to future quantum attacks against elliptic-curve cryptography, particularly ECDSA over secp256k1.

The study examines historical public-key exposure on Litecoin and potential cross-chain key reuse involving Bitcoin and Dogecoin. It also investigates the reuse of previously revealed P2SH and P2WSH scripts.

The purpose is to establish an evidence-based picture of the observable quantum exposure of Litecoin's transparent UTXO set.

This project does not predict when a cryptographically relevant quantum computer will become available.

## 2. Research Independence

This survey is a standalone research project. Although it is related to PQCryptoLab's LTC-PQM migration research, it does not depend on that protocol or any particular post-quantum migration design.

The objective is to measure and report the evidence objectively, including findings that may strengthen, weaken, or otherwise change the case for different migration approaches.

The research methodology is defined before data collection. Definitions and methods will be versioned, and subsequent changes will be documented.

## 3. Research Questions

The study aims to answer the following questions:

- How is Litecoin's transparent UTXO set distributed across output and script types?
- How many single-key outputs have public keys previously revealed on Litecoin?
- How many have corresponding public keys revealed on Bitcoin or Dogecoin?
- How many hashed-key outputs have no observed public-key reveal in the examined data?
- How are exposed and unexposed outputs distributed by age and value?
- How frequently are Litecoin P2SH and P2WSH scripts reused on the same or other examined chains?
- Which public keys can be extracted from known scripts and independently verified?

Results will distinguish measurable quantities from lower-bound estimates and findings subject to interpretation limits.

## 4. Exposure Classification

Single-key hashed outputs will be assigned to the following categories:

| Category | Meaning |
|---|---|
| E0 | No observed public-key reveal in the examined chains |
| E1 | Public key previously revealed on Litecoin |
| E2 | Public key revealed on Bitcoin or Dogecoin, but not observed on Litecoin |
| E3 | Unclassifiable output |

These categories describe observable blockchain evidence. E0 does not mean that an output is guaranteed to be safe or spendable.

Other output types with publicly visible keys are not classified as E0. P2SH and P2WSH are examined separately under the Script Track. P2TR is handled conditionally and separately if its inclusion criteria are satisfied.

### Script Track

P2SH and P2WSH outputs are examined separately.

The research distinguishes:

- Script reuse on Litecoin.
- Exact script reuse on other examined chains.
- Script templates and decoded public keys.
- Independently observed public-key reveals.
- Nested single-key commitment matches.

A script match does not prove that all associated private keys are known, that the funds are spendable, or that the current owner can access them.

## 5. Scope

The primary research scope is Litecoin's transparent UTXO set.

Planned output types include:

- P2PK
- P2PKH
- P2WPKH
- P2SH
- P2WSH
- P2TR, only if Litecoin mainnet activation and supported functionality are independently verified.

MWEB is treated as a separate research track. Its internal outputs, keys, and exposure are not inferred from transparent-chain data.

Bitcoin and Dogecoin are examined as potential sources of historical cross-chain key or script reuse, not as independent targets of this survey.

## 6. Methodology and Reproducibility

The research is designed around a fixed blockchain snapshot and reproducible analysis.

The methodology includes:

1. Recording the snapshot time, block height, block hash, and chain tip information.
2. Reconstructing the transparent Litecoin UTXO set.
3. Classifying outputs from raw scriptPubKey bytes rather than address strings.
4. Identifying public-key reveal events.
5. Comparing verified secp256k1 curve points across examined chains.
6. Matching scripts using exact script bytes and independently recomputed commitments.
7. Reconciling reconstructed UTXO totals against Litecoin Core.
8. Publishing aggregate results, validation records, and reproducibility materials.

A HASH160 match or an identical address alone is not sufficient evidence that two outputs use the same public key.

The complete methodology will be published in the research pre-registration document before data collection begins.

## 7. Interpretation and Limitations

This survey measures observable blockchain evidence. It cannot establish:

- Whether an individual currently possesses a private key.
- Whether an output can actually be spent by its current owner.
- Whether funds are lost, abandoned, or actively controlled.
- Whether a future quantum computer will be capable of breaking a particular key.
- Whether an output without an observed public-key reveal is guaranteed to be secure.

The term **migratable** is deliberately avoided as a classification: blockchain data alone cannot prove current private-key possession.

The study will report UTXO counts, LTC values, unique commitments, and unique public keys as separate measurement units.

## 8. Research Status

**Current phase: Phase 0 — Research design and pre-registration.**

The v1.2 pre-registration is a draft awaiting technical review and explicit approval. Gate G0 has not been passed.

At this stage:

- No survey-specific research code has been written or modified.
- No blockchain data has been downloaded for this survey.
- No Litecoin, Bitcoin, or Dogecoin node has been installed or started for this survey.
- No exposure measurements have been performed.
- No conclusions about Litecoin's measured exposure are available.
- The separate LTC-PQM repository and implementation have not been modified as part of this survey.

Research execution will begin only after the methodology and initial approval criteria have been reviewed and approved.

**Current research protocol:** [Phase 0 — Research Pre-registration v1.2](docs/preregistration/PHASE-0-RESEARCH-PREREGISTRATION-v1.2.md)

The v1.2 document is a draft awaiting technical review and explicit approval. Gate G0 has not been passed.

## 9. Repository Structure

The repository will evolve as the research progresses.

Planned structure:

```text
litecoin-quantum-exposure-survey/
├── README.md
├── docs/
│   ├── preregistration/
│   ├── methodology/
│   ├── evidence/
│   └── results/
├── src/
├── tests/
├── data/
│   └── README.md
└── LICENSE
```

Large blockchain datasets and sensitive or unnecessary raw material will not be committed to the repository. Published datasets will be selected and documented according to the research methodology.

## 10. Relationship to LTC-PQM

LTC-PQM is a separate experimental research project exploring possible post-quantum migration mechanisms for Litecoin.

The Quantum Exposure Survey is independent of LTC-PQM and does not assume that its proposed migration approach is necessary, sufficient, or technically feasible.

Repository: https://github.com/PQCryptoLab/ltc-pqm

## 11. Collaboration and Independent Review

PQCryptoLab welcomes constructive technical feedback, independent methodology reviews, reproducibility checks, and research collaboration.

All contributions and reuse of project materials are subject to the applicable repository license.

## 12. Project

**PQCryptoLab — Post-Quantum Cryptography Research**

Repository:  
https://github.com/PQCryptoLab/litecoin-quantum-exposure-survey

Organization:  
https://github.com/PQCryptoLab

---

*Independent research. Reproducible measurements. Evidence before conclusions.*
