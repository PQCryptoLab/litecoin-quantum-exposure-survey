# Phase 0 — Research Pre-registration v1.2
## Litecoin Quantum Exposure Survey

**Research initiative:** PQCryptoLab  
**Version:** 1.2 — draft for review and approval  
**Status:** Phase 0; Gate G0 has not been passed  
**Date:** 28 December 2026  

> **Execution status:** No blockchain data have been collected for this survey. No Litecoin, Bitcoin, or Dogecoin node has been installed or started for this project. No survey code has been written or modified, and no chain data have been downloaded. The LTC-PQM repository and implementation have not been modified as part of this survey.

This document is a proposed research protocol, not a report of findings. It does not authorize execution. Only an explicit written approval identifying this exact version may pass Gate G0.

---

## Change log from v1.1

Version 1.2 retains the research scope and safeguards of v1.1, subject to the clarifications below. Version 1.1 remains preserved as a separate, unchanged draft.

| ID | Area | v1.2 change |
|---|---|---|
| C1 | Exposure categories | Clarifies that E0 applies only to hashed-key outputs for which a hidden public key is committed. P2PK and other outputs with a public key visible at rest are not E0. P2TR is handled in its own conditional track. |
| C2 | Output partitions | Makes the separation explicit: single-key hashed outputs use E-categories; P2SH/P2WSH use the Script Track; P2TR is separately reported if its activation gate passes; other output types are composition or diagnostic rows unless a rule is approved. |
| C3 | Snapshot selection | Replaces the ambiguous “check 500 following blocks” test. The snapshot is selected by searching backward from the highest block that already has at least 100 confirmations. The first block encountered with timestamp ≤ T0 is therefore the greatest-height qualifying block. |
| C4 | Stage labels | Requires Litecoin-only results to be labelled E0-LTC / S0-LTC or described explicitly as “no observed reveal on Litecoin”; cross-chain E0 and S0 claims are prohibited until Stage 2 is complete. |
| C5 | P2TR | Separates output key, internal key, and script-path keys, and prohibits combining them into one generic exposure count. |
| C6 | Hardware and storage | Clarifies that all memory and storage figures are proposed guardrails, not measured facts. The drive assignment, free space, drive health, and actual feasibility must be verified before sync. |
| C7 | Approval and unresolved decisions | Adds a decision register distinguishing decisions required before G0 from matters that can remain open until later gates. No approval is inferred from silence or from publishing this draft. |

---

## 1. Purpose, strategic framing, and research questions

This protocol defines, before data collection, how the Litecoin Quantum Exposure Survey will identify, measure, validate, and report observable evidence relevant to quantum attacks on elliptic-curve cryptography, particularly public-key exposure involving secp256k1.

The primary subject is Litecoin's **transparent Unspent Transaction Output (UTXO) set** at a defined blockchain snapshot. The survey measures observable public-key and script-reveal evidence. It does not measure ownership, intent, private-key possession, loss, or actual spendability. It makes no prediction about when a cryptographically relevant quantum computer will exist.

### 1.1 Independence and publication commitment

The survey is a standalone research project. It is related to PQCryptoLab's LTC-PQM migration research but does not depend on that protocol, its proof system, or any particular post-quantum migration design.

The objective is to report evidence objectively, including results that weaken, fail to support, or materially change the case for LTC-PQM or any other migration proposal. Definitions are fixed in the approved and tagged pre-registration. Any later change must be documented in a dated amendment, and results must identify the protocol version under which they were produced.

The project authors have an interest in the broader topic because they are also developing LTC-PQM. Safeguards include pre-registration before collection, independent validation, transparent aggregate reporting, a deviation log, and external review before final publication.

### 1.2 Research questions

| ID | Research question | Expected result type |
|---|---|---|
| RQ1 | How is the transparent Litecoin UTXO set distributed across output and script types, by count and value? | Census of the defined snapshot |
| RQ2 | How many single-key hashed outputs have a matching public key revealed on Litecoin? | Observable lower bound |
| RQ3 | How many eligible Litecoin hashed-key outputs have a matching public key revealed on Bitcoin or Dogecoin but not on Litecoin? | Observable lower bound; Stage 2 only |
| RQ4 | How many eligible hashed-key outputs have no matching key reveal in all examined chains? | Observable classification with strong interpretation limits |
| RQ5 | How are outputs in each category distributed by creation height, age, and value? | Snapshot census and derived distributions |
| RQ6 | How many Litecoin P2SH and P2WSH outputs have their committed scripts revealed on Litecoin? | Observable lower bound |
| RQ7 | How many Litecoin P2SH redeemScripts or P2WSH witnessScripts have exact matches on the other examined chains? | Observable lower bound; Stage 2 only |
| RQ8 | For known scripts, what script templates and valid secp256k1 public-key points can be decoded, and how many decoded points are independently revealed elsewhere? | Separate script-analysis measurements |
| RQ9 | How do results change under the pre-registered sensitivity checks? | Sensitivity analysis |

RQ6/RQ7 (script reuse), script parsing/key extraction, and independent key-reveal events are separate measurements. A known script does not establish that all its keys are accessible, that a threshold can be met, or that funds are spendable.

### 1.3 Measurement units

The following units are always reported separately and are never added together:

1. UTXO count;
2. total value in litoshi;
3. number of distinct commitments (for example HASH160 values or script hashes); and
4. number of distinct verified secp256k1 public-key points.

Where relevant, the number of distinct scripts and the number of script-reveal events are also reported separately. One key or script may correspond to multiple outputs or reveal events.

---

## 2. Formal definitions

### 2.1 Public keys and curve-point identity

The key analysis concerns secp256k1. A valid public key is a finite point `Q` on the curve, not the point at infinity. A candidate encoding is accepted only after decoding and curve validation.

`Q = xG`, where `1 ≤ x < n`. The canonical identity of a key is its compressed SEC1 encoding. Compressed (33-byte), uncompressed (65-byte), and hybrid (65-byte) encodings are parsed where encountered. Hybrid encodings and malformed or off-curve key-like byte strings are recorded separately as diagnostics; they are not silently treated as valid keys.

For a valid point `Q`, define:

- `h_c(Q) = HASH160(SEC1_compressed(Q))`
- `h_u(Q) = HASH160(SEC1_uncompressed(Q))`

where `HASH160(data) = RIPEMD160(SHA256(data))`.

A P2PKH commitment may match either supported serialization when the corresponding reveal is validated against the spent output. Standard P2WPKH matching uses the compressed-key commitment. Any non-standard uncompressed P2WPKH match is recorded as an anomaly, not silently merged into the standard count.

Cross-chain key identity is established by comparing the verified curve point `Q`, not by comparing address strings or HASH160 values alone.

### 2.2 Script commitments and script-reveal events

A P2SH output commits to a redeemScript `R` using `HASH160(R)`. A P2WSH output commits to a witnessScript `W` using `SHA256(W)`.

A script-reveal event is recorded when a spend reveals the script committed to by the output being spent:

- P2SH: the redeemScript is extracted from the spending input's scriptSig according to the applicable script rules;
- P2WSH: the witnessScript is extracted from the witness stack;
- P2SH-wrapped P2WSH: the redeemScript witness program and the witnessScript are recorded as distinct items with their distinct commitments.

An event is accepted only if the extracted script bytes recompute to the commitment of the output being spent. The event record includes chain, block height, transaction/input reference in the private working data, script type, commitment, and exact script bytes. Public reports will not disclose transaction references or script bytes.

An exact cross-chain script match requires both a matching commitment and byte-for-byte equality of the retained script bytes after recomputation. A hash match alone is insufficient evidence for the final match record.

Script reuse means only that the exact script bytes were revealed on an examined chain by the relevant snapshot. It does not establish that the associated keys are known, that spending conditions can be satisfied, or that the same script has identical meaning under different chains' rules.

### 2.3 Key-reveal events

A key-reveal event is a verified observation of a public-key point `Q` from one of these sources:

1. **Key visible in an output script:** for example, P2PK or another in-scope script template that directly contains a public key.
2. **P2PKH spend:** a public key in the spending input is decoded and its HASH160 matches the spent output's commitment.
3. **P2WPKH spend:** a public key in the witness is decoded and its compressed-key HASH160 matches the spent output's commitment.

Only confirmed on-chain events at or before the relevant snapshot height are included. Mempool observations are excluded. A key-like byte string that fails decoding, curve validation, or commitment verification is not a valid reveal event.

### 2.4 What “exposed” means in this survey

For an eligible hashed-key output, a **same-chain observed reveal** exists when a validated Litecoin key-reveal event contains a point whose relevant serialization commitment matches that output.

A **cross-chain observed reveal** exists when no matching Litecoin reveal is observed, but a validated Bitcoin or Dogecoin key-reveal event contains the same curve point and the point matches the Litecoin output commitment under the applicable serialization rule.

An output is **observed-reveal-free** only when no matching reveal event is found in the chains actually examined, up to their recorded snapshot heights. This is strictly an observation about the examined data, not a statement about private-key secrecy or safety.

---

## 3. Scope and output-type handling

Output types are classified from raw `scriptPubKey` bytes, not address strings. Address encodings differ between chains and are not a reliable basis for cross-chain script classification. The purpose-written classifier will be tested against hand-verified examples and compared with an independent source where available. Disagreements are logged and resolved under the pre-registered rules.

| Output type | Treatment |
|---|---|
| P2PK | Public key visible at rest; reported in the key-visible composition/results track, not E0 |
| P2PKH | Hashed-key exposure categories, E0–E3 |
| P2WPKH | Hashed-key exposure categories, E0–E3, with standard compressed-key rule |
| P2SH | Script Track; nested single-key commitment matches may be reported as a separate sub-result |
| P2WSH | Script Track |
| P2TR | Separate conditional Taproot track, only if the activation/functionality gate in §3.2 passes |
| Bare multisig and other scripts with visible keys | Composition and key-visible diagnostics; not forced into E0 |
| OP_RETURN and provably unspendable outputs | Excluded from spendable UTXO exposure categories and reported separately |
| Non-standard or malformed scripts | Unclassifiable/diagnostic reporting; never silently discarded |
| MWEB-related data | Separate track; never included in transparent UTXO totals |

### 3.1 P2SH and P2WSH — Script Track

For every Litecoin P2SH/P2WSH output in the snapshot, the survey separately records:

1. whether an exact script reveal exists on Litecoin;
2. whether an exact script reveal exists on the other examined chain(s), within the permitted script-type scope;
3. the recognised script template, key-like pushes, valid curve points, malformed key-like pushes, and threshold where reliably parsed;
4. whether decoded key points also appear in independent key-reveal events; and
5. nested single-key commitment matches, where applicable, as a sub-label rather than a Script Track class.

For P2SH, the cross-chain script search covers Bitcoin and Dogecoin. For P2WSH, it covers chains confirmed to support the relevant witness functionality. Dogecoin SegWit support must be verified from authoritative implementation/consensus evidence before any such scope is claimed; it is not assumed.

### 3.2 P2TR — conditional Taproot track

Taproot is not assumed to be active or supported on Litecoin mainnet. Before P2TR enters the measured scope, a dated evidence note must establish:

- authoritative evidence of mainnet activation;
- the first verifiable P2TR output and spend, with block references retained privately for audit; and
- which functions are actually supported, including key-path spending, script-path spending, and relevant tapscript functionality.

If the gate passes, the following remain separate:

- **Output key:** the x-only key visible in the output script;
- **Internal key:** the pre-tweak key, not inferable from the output key alone and only observable where the relevant spend data reveal it; and
- **Script-path keys:** keys parsed from revealed tapscripts.

These are not combined into a single generic “exposed key” total. If the gate does not pass, P2TR may appear in the output-composition table only, with no exposure conclusion.

### 3.3 MWEB

MWEB is outside the transparent UTXO measurement. If public and node-supported data permit, a separate descriptive section may report peg-in/peg-out amounts and node-reported aggregate totals. No inference is made about MWEB-internal outputs, keys, owners, or quantum exposure. MWEB quantities are never added to transparent-chain UTXO totals.

---

## 4. Exposure categories and Script Track classes

Every in-scope transparent UTXO is assigned to one applicable reporting partition. P2SH/P2WSH outputs are not assigned to the E-categories. P2TR is reported separately if its gate passes. Other output types are handled according to §3.

### 4.1 E-categories — eligible single-key hashed outputs

E-categories apply to P2PKH and P2WPKH outputs whose public key is committed by a hash and not visible in the output itself. They do not apply to P2PK, P2TR, P2SH, or P2WSH.

| Code | Label | Assignment rule |
|---|---|---|
| E0 | No observed corresponding key reveal | Eligible P2PKH/P2WPKH output with no matching key-reveal event in all chains examined for the stated stage |
| E1 | Same-chain observed key reveal | A matching Litecoin key-reveal event exists for the eligible P2PKH/P2WPKH commitment |
| E2 | Cross-chain observed key reveal only | No matching Litecoin reveal exists, but a matching verified Bitcoin or Dogecoin key-reveal event exists |
| E3 | Unclassifiable | Malformed, anomalous, or ambiguous output that cannot be assigned reliably under the rules |

**Stage-specific reporting rule:** During Stage 1, only Litecoin is examined. The corresponding E0 result must be labelled **E0-LTC** or described as “no observed reveal on Litecoin”; it must not be described as no reveal across all chains. E2 is not computed until Stage 2 is completed. After Stage 2, E0 may be used only for the full set of chains actually examined, with the coverage stated.

Precedence for eligible hashed-key outputs is E1, then E2, then E0; E3 is used only when the rules cannot decide. Public-key-visible-at-rest types such as P2PK are reported outside the E-categories. P2SH/P2WSH script key extraction does not move the associated output into E1 or E2.

### 4.2 Script Track classes — P2SH/P2WSH

| Code | Label | Assignment rule |
|---|---|---|
| S0 | No observed script reveal | No exact script match on any chain examined for the stated stage |
| S1 | Script revealed on Litecoin | An exact script reveal exists on Litecoin; other-chain matches may also exist |
| S2 | Script revealed only on another examined chain | No Litecoin match, but an exact match exists on an eligible other chain |
| S3 | Unclassifiable | Malformed or non-standard commitment/script that cannot be assigned reliably |

During Stage 1, S0 must be labelled **S0-LTC** or “script not found on Litecoin”. S2 is not computed. Script reuse, script parsing/key extraction, and independent key-reveal results are published in separate tables.

### 4.3 Reporting rules

For each applicable category/class, report UTXO count and value separately, and where relevant distinct commitments, distinct scripts, distinct verified key points, and age distributions. Excluded/unspendable outputs, burn-pattern commitments, and MWEB are reported separately and not silently removed from denominators.

The terms “safe”, “unexposed”, “recoverable”, “spendable”, and “migratable” must not be used as conclusions based solely on these classifications. Preferred wording is “observed”, “no observed reveal”, and “lower bound”.

---

## 5. Data sources, snapshot rule, and collection stages

The work is staged to limit resource use and avoid unnecessary chain downloads.

- **Stage 1:** Litecoin Core full node and Litecoin-only reconstruction/analysis.
- **Stage 2:** Bitcoin and Dogecoin key/script reveal comparison, only after Gate G3 explicitly approves the method and resource plan.

No Bitcoin or Dogecoin node is to be installed before G3 approval. A validated external dataset may be considered at G3, but its completeness must be checked against node-parsed samples.

### 5.1 Snapshot rule

A single UTC reference time `T0` is recorded only when G0 is explicitly passed. Each chain has its own snapshot block, selected against that same `T0` and its own best-chain tip at capture.

For each chain:

1. Record the capture time in UTC, the best-chain tip height, and the best-chain tip hash.
2. Define the eligible search ceiling as `tip_height - 99`, so any block at or below that height has at least 100 confirmations at capture (counting the block itself as confirmation one).
3. Starting at that eligible height, examine blocks in descending height order. Select the first block whose header timestamp is not later than `T0`.
4. This is the greatest-height block satisfying both conditions: its timestamp is ≤ `T0`, and it has at least 100 confirmations at capture. Because timestamps are not strictly monotonic, the search is by height, not by assuming timestamp order. A fixed “next 500 blocks” test is not used as proof of maximality.
5. If no eligible block is available yet, wait and repeat the selection against the later best-chain tip while keeping `T0` unchanged.
6. If a reorganisation removes the selected block before the capture record is finalised, discard that attempt and repeat against the new best chain, preserving `T0`.
7. Record the snapshot height, block hash, block header timestamp, capture time, tip height/hash, node name/version, and the selection procedure/version.

All measurements describe the chain state through the selected snapshot block. Later blocks and mempool data are excluded. The recorded block hash and chain-specific node/version information allow the snapshot to be independently located and checked.

For cross-chain Stage 2, the same `T0` is used, but each chain's own tip and snapshot height are recorded. Differences in chain block times and confirmation states are not hidden by pretending the snapshot heights are simultaneous.

### 5.2 Stage 1 — Litecoin

| Purpose | Primary source / method | Notes |
|---|---|---|
| Reference UTXO totals and value | Litecoin Core `gettxoutsetinfo` at snapshot | Exact RPC output archived privately; version and parameters recorded |
| UTXO content | Reconstruction from validated blocks; node dump only if supported by the pinned release | No undocumented or unverified dump capability is assumed |
| Key/script reveal events | Sequential parsing of blocks from genesis through snapshot, resolving each input against the reconstructed spent-output state | Same-block transaction ordering must be handled correctly |
| Independent comparison | Optional external dataset for aggregate comparison | Used only after freshness, scriptSig, witness, and coverage are validated |

The node is planned to sync from genesis with full validation using peer data, not third-party bootstrap files. The exact release, published checksum, signature-verification result, configuration, and relevant RPC outputs are recorded. Technical choices such as transaction index versus a self-built index are made at G1 from measured resource costs.

Stage 1 produces a private frozen list of Litecoin commitments needed to filter Stage 2: eligible key commitments, P2SH commitments, and P2WSH commitments. This list is not published.

### 5.3 Stage 2 — Bitcoin and Dogecoin

Stage 2 requires only reveal events relevant to Litecoin commitments, not a full reconstruction of the other chains' UTXO sets. The proposed design is a filtered two-pass process:

1. Use the frozen Stage 1 commitment list as the filter.
2. Parse candidate key/script reveal events from the approved other-chain source(s), recompute the relevant commitment, and retain only events that match a Litecoin commitment.

For retained key events, preserve the original public-key bytes and verified curve point. For retained script events, preserve exact script bytes and recompute HASH160 or SHA256 as applicable. This supports audit of each reported match while limiting stored data.

Whether Stage 2 uses local nodes, validated public datasets, or a combination remains a G3 decision. Any external dataset must be checked for completeness of scriptSig and witness data against a pre-selected sample parsed directly from a node. Chain-specific functionality (including Dogecoin SegWit support) must be verified before it is included in the scope.

### 5.4 Provenance

For every input and generated artifact, record source, retrieval/capture time in UTC, software/tool versions, configuration, and SHA-256 checksum. Results must be derivable from the recorded inputs and versioned code. Any missing provenance is disclosed and the affected result is not presented as fully reproducible.

---

## 6. Double counting, anomalies, and false matches

- A UTXO is identified by its outpoint (transaction ID and output index) and appears once in the reconstructed snapshot.
- The sum of classified, excluded, and separately tracked outputs must reconcile to the node's reference totals under the agreed definitions.
- UTXO counts, values, commitments, scripts, reveal events, and distinct key points are separate units.
- Compressed and uncompressed commitments for one curve point are separate commitments but one key point.
- A nested P2SH-P2WPKH output and a native P2WPKH output may be separate UTXOs associated with the same key point; both outputs count, the key point counts once.
- A script reused by multiple UTXOs counts once in a distinct-script table and once per outpoint in UTXO tables.
- A key decoded from a script is not a key-reveal event unless it is independently observed under §2.3.
- Cross-chain key matches require the same validated curve point. An address or HASH160 match alone is not sufficient.
- Cross-chain script matches require retained bytes and a recomputed commitment. Hash-only matches are diagnostic candidates, not accepted matches.
- If one commitment appears to correspond to different valid points or different script byte strings, the case is logged as an anomaly and excluded from ordinary match totals until independently resolved.
- Burn-pattern/sentinel commitments (including all-zero, all-one, and unusually repeated values) are flagged and reported separately under pre-registered rules; they are not silently mixed with ordinary outputs.
- Classical weak-key/puzzle cases are flagged separately so classical exposure is not confused with quantum exposure.
- Dust, coinbase maturity, and provably unspendable/data outputs are handled through explicit inclusion/exclusion sensitivity checks, not silent filtering.
- Reveals after a chain's snapshot are excluded. Transactions within a block are processed in consensus order so same-block spends are handled correctly.

---

## 7. Validation, reproducibility, and publication safeguards

This is a census of a defined finite snapshot, not a sample survey. The principal uncertainty is therefore definition, data coverage, and implementation error rather than sampling error.

| ID | Validation | Proposed pass criterion |
|---|---|---|
| V1 | Reconcile reconstructed UTXO count and total value against Litecoin Core at the snapshot | Exact agreement under the same scope; any unexplained difference stops analysis |
| V2 | Compare UTXO-set/state hash where the node exposes a compatible hash | Exact agreement using the same serialization/method, or a documented reason it cannot be compared |
| V3 | Classifier and parser tests | All hand-verified examples, supported key encodings, script types, malformed cases, and known P2SH/P2WSH reveal examples pass |
| V4 | Independent implementation | A separately implemented parser/classifier produces identical tables on a pre-selected block range; full-snapshot comparison if feasible |
| V5 | Random manual audit | Proposed sample: 200 items per relevant category/type plus 200 script matches and 200 key decodings; zero errors required for the sampled set, with limitations stated |
| V6 | Published-figure comparison | Any comparable published figure is reproduced where possible; all differences are explained or reported as unresolved |
| V7 | Determinism | Re-running the pipeline on identical inputs produces byte-identical canonical output tables, excluding explicitly variable metadata |
| V8 | Script-match recomputation | Every accepted script match recomputes from retained bytes; failures are removed and logged |

The proposed V5 sample sizes and zero-error criterion are review items, not a claim that a finite sample proves the absence of all errors. If the sample design changes, the rationale and statistical interpretation must be documented before results are examined.

### 7.1 Sensitivity analysis

The main tables are recomputed over a pre-registered grid, subject to feasibility:

- dust threshold: no threshold and two documented alternative thresholds;
- inclusion/exclusion of flagged burn/data outputs;
- inclusion/exclusion of hybrid-key anomalies;
- snapshot shifts of ±1,000 blocks, with all resulting snapshot hashes recorded; and
- any additional parameter approved before data collection.

The exact numeric dust thresholds must be selected and documented before G0. Results that change materially across the grid are labelled sensitive/unstable rather than presented as a single robust figure.

### 7.2 Reproducibility package

The repository is expected to contain the approved pre-registration, amendments/deviation log, data dictionary, source code and tests, exact software versions, checksums, snapshot capture record, aggregate tables, validation records, and instructions for reproducing the analysis. Large raw blockchain data are not committed; they are obtained from the relevant chains. Private working data and commitment filters are not published.

### 7.3 Publication and privacy

Only aggregate results are published. Do not publish addresses, public keys, HASH160 values, script hashes, scripts, outpoints, wallet labels, or rankings of holders. Proposed small-cell rule: any cell with fewer than 10 members is reported as a bounded range or suppressed, not as an exact count. This threshold requires approval before G0.

Claims must use “observed” and “lower bound” language. The survey does not publish target lists or identify individual holders. Any unforeseen privacy or security risk triggers review before publication.

---

## 8. Hardware, memory, and storage plan

Stage 1 is planned for the existing Windows 10 server. All figures below are planning inputs or proposed guardrails, not verified measurements. No drive is to be formatted, repartitioned, or cleared as part of this draft.

### 8.1 Existing machine (operator-provided specifications; verify before G1)

| Component | Reported configuration | Research implication |
|---|---|---|
| OS | Windows 10 | Exact edition/build to be recorded |
| CPU | Intel Core i5-4570S, 4 cores, 2.90 GHz | Older CPU; sync and validation duration must be measured |
| RAM | 8 GB DDR3 | Primary constraint; avoid assuming node and analysis can run together |
| Fast storage | C: 489 GB SSD | Operator estimates about 400 GB could be freed; actual free space must be measured |
| Bulk storage | Multiple HDDs, including J: 14.5 TB and other large volumes | Exact drive letters, capacities, free space, model, interface, recording type, and SMART health must be checked before assignment |

The operator has also reported substantial HDD capacity on other volumes. The final assignment of blocks, chainstate, indexes, processing databases, logs, and backups is deliberately not fixed until the current free-space and drive-health inventory is recorded.

### 8.2 Memory criteria — proposed, subject to G1 baseline

Record an idle baseline for at least one hour before sync. Sample Windows performance counters every 60 seconds and write logs to an HDD. Record both process-level and whole-machine measurements; they are not interchangeable.

| Criterion | Measurement | Proposed guardrail |
|---|---|---|
| M-A: Litecoin Core | Node process private working set; database cache setting | Peak process private working set ≤4.0 GB; initial database cache ≤2.0 GB |
| M-B: whole machine | Total memory in use and available physical memory | 95th percentile in-use ≤6.0 GB; available memory must not remain below 1.0 GB for more than five consecutive minutes |
| M-C: pagefile | Pagefile use and page-in activity | Pagefile use ≤1.0 GB as a five-minute average; no sustained heavy paging relative to the measured idle baseline |

These are provisional limits. At G1 they must be checked against the idle baseline and actual Windows measurements. If the machine cannot satisfy them, the correct action is to stop and revise the design, not silently relax the limits.

Proposed phase operation:

- **Sync:** Litecoin Core only; all M-A/M-B/M-C criteria apply.
- **Processing:** preferably stop the node and run the analysis tools separately. If the node must remain active, M-A continues to apply and analysis tools are provisionally limited to 3.0 GB; whole-machine and paging criteria still apply.
- **Validation:** same resource policy as processing.

### 8.3 Storage classes and placement options

| Class | Data | Preferred placement | Notes |
|---|---|---|---|
| 1 | Block files and undo data | HDD if the pinned Litecoin Core release supports a separate block directory; otherwise SSD if it fits | Verify actual command/configuration support for the selected release before use |
| 2 | Block index | SSD preferred | Random-read workload |
| 3 | Chainstate | SSD strongly preferred | Random reads/writes; HDD only as a last-resort option after measured sync-time projection |
| 4 | Optional transaction/other indexes | SSD preferred | Enable only if the chosen analysis design needs them |
| 5 | Reconstructed UTXO set, reveal events, commitment filters, processing databases | SSD if it fits; otherwise HDD with batch/sorted processing | Exact size unknown until measured |
| 6 | Logs, RPC captures, checksums, result tables, backups | HDD; second copy on a separate physical disk | Keep reproducibility records separate from rebuildable chain data |

Proposed placement options:

- **A:** Classes 1–5 on SSD only if measured/projected use is ≤340 GB, preserving at least 15% of the approximately 400 GB planned free space.
- **B:** Classes 2–5 on SSD and class 1 on HDD, if A does not fit and classes 2–5 fit within the 340 GB working limit.
- **C:** Class 3 (chainstate) also on HDD only if A and B do not fit and a measured/projection-based sync estimate is within the proposed 30-day limit. This is a fallback, not the preferred design.

All thresholds remain proposals until G0 approval. Actual free space, filesystem, disk health, and drive assignment must be recorded before G1. The free-space margin must still hold after sync. Rebuildable chain data need not be backed up; snapshot records, raw reference RPC outputs, logs, result tables, checksums, and source artifacts must be backed up to two physical disks.

### 8.4 Measurements versus estimates

At G1/G2, measure chain data size by class, chainstate/index size, sync wall time, process peak and 95th-percentile memory, available memory, pagefile use, disk throughput, full-block scan time, and intermediate-table sizes.

Sync duration and analysis memory requirements are not currently known. They must not be represented as measured facts. If the reconstructed UTXO set does not fit in RAM, use a disk-backed or sorted-batch design only after benchmarking it within the approved limits.

No Bitcoin/Dogecoin full node, cloud compute, or hardware purchase is planned before G3 review.

---

## 9. Limitations and uncertainties

1. **Private-key possession is unobservable.** Blockchain data cannot establish whether a current owner still possesses a private key. Lost, destroyed, inherited, custodial, shared, and actively controlled coins cannot be distinguished from chain data alone.
2. **No observed reveal is not proof of no reveal.** A key may be known through off-chain publication, extended public-key leakage, wallet/software disclosure, compromised devices, or other channels absent from the examined chains. E0 is therefore an upper bound on outputs with no observed reveal in the examined data, not a guarantee of secrecy or safety.
3. **Stage 1 is Litecoin-only.** Until Stage 2 is completed, E0-LTC and S0-LTC mean only that no matching reveal was found on Litecoin. E2 and S2 are not computed.
4. **Cross-chain coverage is limited.** Only the chains and reveal types actually examined are covered. Other chains, forks, private disclosures, and off-chain sources are outside scope.
5. **Known script does not mean spendable funds.** Script bytes or decoded keys do not establish private-key possession, satisfaction of thresholds, or the ability to spend.
6. **Script Track is a lower bound.** Only scripts revealed by observed spends can be matched. An S0-LTC output may have a script known off-chain or on another chain not yet examined.
7. **Taproot is conditional.** P2TR exposure analysis is excluded unless the Litecoin mainnet evidence gate passes.
8. **MWEB is separate.** No inference is made about MWEB-internal outputs, keys, or quantum exposure.
9. **Implementation risk remains.** Parser/classifier bugs may bias results. Validation reduces but cannot eliminate this risk.
10. **Snapshot dependence.** Results describe a defined snapshot. Sensitivity checks do not substitute for a time-series study.
11. **Definitions are study-specific.** Definitions are open to criticism and revision before approval; after approval, changes require dated amendments.
12. **Resource estimates are unverified.** Disk use, sync time, and memory requirements are measured only at the relevant gates.
13. **No protocol conclusion.** The survey does not demonstrate the safety, necessity, or feasibility of LTC-PQM or any other migration proposal.
14. **Cryptographic threat model is limited.** The survey measures observable public-key exposure relevant to potential attacks on secp256k1. It does not model all quantum algorithms, implementation weaknesses, or non-elliptic-curve risks.

---

## 10. Go/no-go gates

A gate is passed only when every required criterion is met and the result is recorded in the repository. No gate is passed implicitly. In particular, G0 requires explicit written approval naming this exact version.

| Gate | Purpose | Go criteria | No-go action |
|---|---|---|---|
| G0 | Authorise Phase 1 | Explicit written approval of v1.2; all pre-G0 decisions in §11 resolved; T0 recorded in UTC at approval; no survey data collected before approval | Do not install, sync, download, or analyse |
| G1 | Litecoin node feasibility | Official release selected; checksum/signature verified; idle baseline recorded; disk health and actual free space checked; node sync feasibility and `gettxoutsetinfo` verified; required block-directory/index/dump capabilities documented; storage and memory limits satisfied; snapshot procedure tested | Stop and redesign resource/storage plan; no analysis |
| G2 | Stage 1 result validity | V1, V3, V5, V7 pass; V2 passes or is documented as unavailable; V4 passes on pre-selected block range; storage margin holds; Taproot gate outcome documented | Do not publish Stage 1 findings; fix and rerun from raw inputs |
| G3 | Stage 2 decision | Stage 1 resource results published; Stage 2 projected capacity has proposed ≥25% margin or validated external data source exists; operator explicitly approves the selected method and scope | Remain Litecoin-only; publish only with Stage 1 limitations |
| G4 | Stage 2 result validity | Cross-chain key/script event completeness and false-match checks pass; V6 and V8 completed; matches use verified curve points or retained exact script bytes | Withhold cross-chain results; publish Stage 1 only |
| G5 | Final publication review | At least one reviewer outside the project reviews definitions and aggregate results; privacy/claims policy and amendment/deviation logs are checked; no prohibited identifying data are present | Delay final publication until resolved |

**Hard stop:** Any unexplained V1 reconciliation failure halts analysis. Validation rules must not be changed merely to make an observed result pass. Deviations, unexpected node behaviour, and amendments must be logged with date, reason, and impact.

---

## 11. Decisions required before G0

The following decisions must be explicitly resolved before G0. The proposals are not approved merely by appearing here.

| ID | Decision | Current proposal / required action | Status |
|---|---|---|---|
| D1 | Approve the protocol version | Approve v1.2 explicitly or request amendments; preserve v1.1 unchanged | Open |
| D2 | Memory guardrails | M-A 4.0 GB, M-B 6.0 GB 95th percentile with ≥1.0 GB available, M-C pagefile ≤1.0 GB average; initial node cache ≤2.0 GB; validate at G1 | Open |
| D3 | Storage thresholds | 340 GB working threshold, ≥15% free-space margin, Option C proposed 30-day sync ceiling | Open |
| D4 | Other numeric parameters | Stage 2 ≥25% capacity margin; small-cell threshold 10; snapshot sensitivity ±1,000 blocks; dust thresholds to be specified before G0 | Open |
| D5 | Server preparation | Verify actual C: free space; decide whether to free approximately 400 GB; identify HDD volumes for blocks/logs/backups; record model, interface, recording type, and SMART health. No formatting in this draft | Open |
| D6 | Litecoin Core release | Select the official stable release at G1; verify checksum/signature; no download before G0 | Open |
| D7 | Independent validation | Identify who/tool will produce the second implementation and who will conduct the manual random audit; independence from the first implementation must be described | Open |
| D8 | Repository and licensing | Confirm repository location, applicable licence, and how the approved pre-registration will be version-tagged/timestamped. The repository currently must not be assumed to have a licence merely because a README mentions one | Open |
| D9 | Independence commitment | Confirm that results will be reported regardless of whether they support LTC-PQM | Open |
| D10 | Execution responsibility | Confirm that the operator runs commands locally on the server; no remote access or action before G0 | Open |
| D11 | T0 | Confirm that T0 is recorded only at the moment G0 is explicitly passed | Open |

The exact dust thresholds, independent reviewer identity, and Stage 2 data-source choice may be finalised at their relevant gates only if they do not affect the approved definitions or introduce unregistered analysis choices. Stage 2 data-source selection remains a G3 decision. Taproot evidence is documented at G2 if relevant.

---

## 12. Approval record

**This draft is not approved. G0 has not been passed.**

Approval must be an explicit written statement identifying `Phase 0 — Research Pre-registration v1.2` and confirming that the decisions in §11 have been resolved. A repository commit, upload, discussion, or lack of objection is not approval by itself.

| Field | To be completed only upon explicit approval |
|---|---|
| Approved version | |
| Approval statement/reference | |
| Approval date and time (UTC) | |
| T0 (UTC) | |
| Repository commit/tag | |
| Approved by | |

---

## Appendix A — Current execution status

At the time this v1.2 draft is prepared:

- no survey code has been written or modified;
- no Litecoin Core node has been installed or started for this survey;
- no blockchain data have been downloaded;
- no UTXO reconstruction or exposure measurement has been performed;
- no Bitcoin or Dogecoin data source has been selected for execution;
- no conclusion about Litecoin's measured quantum exposure is available; and
- the LTC-PQM project remains separate and unchanged by this survey work.

## Appendix B — Repository relationship

- Survey repository: <https://github.com/PQCryptoLab/litecoin-quantum-exposure-survey>
- Related but independent prototype: <https://github.com/PQCryptoLab/ltc-pqm>
- Research organisation: <https://github.com/PQCryptoLab>

---

*Independent research. Reproducible measurements. Evidence before conclusions.*
