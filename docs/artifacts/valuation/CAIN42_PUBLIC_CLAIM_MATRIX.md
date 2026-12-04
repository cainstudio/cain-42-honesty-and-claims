# CAIN-42 Public Claim Matrix (v4)

**HEAD:** `f1e88429` · **Date:** 2026-10-06 · **Standard:** EVIDENCE > CLAIMS > OPINION
**Sources inspected:** live fetches of `cainstudio.online` (home, `/not-yet`, `/docs/current-state`), `mcpgate.online`, and the repository's signed claim registry `clawx-site/evidence/claims/CAIN42_FINAL_PUBLIC_CLAIMS.json` (67 claims, issued `2026-10-05T20:26:58Z`, git `a38394d4`).

Classification vocabulary: `SUPPORTED` · `PARTIALLY_SUPPORTED` · `UNSUPPORTED` · `AMBIGUOUS` · `OUTDATED` · `MISLEADING`.

---

## 1. Live public claims

| # | Claim (as published) | Class | Decisive evidence |
|---|---|---|---|
| 1 | "Every hosted decision is ordered by a live 4-replica PBFT quorum" | **SUPPORTED, with caveat** | Latest signed hourly proofs: `cain-mr-01` OPERATIONAL 2026-10-06T02:53:24Z (seq 41,529, 4/4 replicas) and `cain-mr-02` OPERATIONAL 02:38:27Z (seq 44,394). Caveat: non-permit verdicts are ordered **deferred** (after the reply). |
| 2 | "4-node Byzantine consensus: 3-of-4 Ed25519 quorum certificates" | **SUPPORTED (self-attested)** | `verify_commit()` checks ≥2f+1 distinct signers against pinned keys; hourly proof `certificate_verified: true`. |
| 3 | "Survives network partitions and a Byzantine replica" | **SUPPORTED (self-attested)** | `C42-PARTITION-BYZANTINE` VERIFIED / "LIVE + DISPOSABLE CLUSTER VERIFIED". |
| 4 | "Every decision signed, hash-chained and verifiable offline" | **SUPPORTED (within limits)** | `C42-DECISION-RECORD-SIGNING` VERIFIED; keys outside DB; real offline verifiers. |
| 5 | "TLA+ model-checked: 7.3M states, 0 violations" | **SUPPORTED (bounded models)** | 27 `.tla` files; the site itself says "bounded models, not a proof of the Python code." |
| 6 | "DAG dissemination anchored and ordered by PBFT" | **PARTIALLY_SUPPORTED** | DAG-assisted consensus code exists; not demonstrated as a distinct production path. |
| 7 | "A tool call routed through MCPGate runs only with a quorum-committed authorization; calls that bypass the gate are not governed by it" | **SUPPORTED (honest caveat)** | Accurate and self-limiting — the boundary is opt-in. |
| 8 | "In the CAIN-45 hypervisor, agent authority is a short-lived, single-use lease" | **SUPPORTED (library)** | `cain45.l5`; not the hosted default. |
| 9 | "An agent cannot grant itself a new capability (tested with scripted agents)" | **SUPPORTED (tested)** | E8 governed-evolution tests; scripts, not arbitrary LLM agents. |
| 10 | "Two replicas' storage lost at once: 0 decisions lost" | **SUPPORTED (drill)** | `C42-DISASTER-RECOVERY` VERIFIED / LIVE VERIFIED. |
| 11 | "4 replicas on 4 servers across 4 regions" | **PARTIALLY_SUPPORTED** | `cain-mr-02` = atl/lax/mia/sjc; `cain-mr-01` = atl/lax/lax/mia (3 regions). All on **one** provider (Vultr). |
| 12 | "Consensus live across three regions over WireGuard" | **SUPPORTED (self-attested)** | WireGuard mesh; still one provider. |
| 13 | Homepage heading: "20 New Enterprise Products — **Now Live in Production**" | **MISLEADING** | The same section labels product #15 `SIMULATED`, #16 & #18 `REFERENCE SOFTWARE`, #20 `NO HARDWARE`, #5 `REFERENCE SOFTWARE`. |
| 14 | "104 AI services live today, one API key" | **PARTIALLY_SUPPORTED / AMBIGUOUS** | Acceptance-test bundle published; "live" means the gateway replies, not customer-validated at scale. |
| 15 | "175 products and features, 95 live today" | **AMBIGUOUS** | Self-counted; no external validation. |
| 16 | "67 signed public claims; 18 verified on the live system" | **SUPPORTED (self-attested)** | Matches registry: 67 claims; 16 LIVE VERIFIED + 2 LIVE+disposable. |
| 17 | "Test reports (1,963 of 1,978 tests passing)" | **PARTIALLY_SUPPORTED / SELF-REPORTED** | Full run not reproducible in this audit; a targeted 23-test slice gave 20 pass / 3 fail (moved artifact). |
| 18 | "22 patent candidates" | **AMBIGUOUS / MISLEADING** | No patent or provisional filed; the site states "no patent filed yet." "Candidate" is a self-classification. |
| 19 | "FIRME AI's own forensic valuation estimates the company at about $2.4 million" | **SELF-PUBLISHED ESTIMATE** | First-party; explicitly "internal estimate," "not independently appraised." |
| 20 | "IP portfolio estimated at about $490k today, and about $1.7M once patents are filed and the inventions run with paying customers" | **SELF-PUBLISHED ESTIMATE** | First-party; no filing, no customers. |
| 21 | "Independent reproduction / third-party verified" | **UNSUPPORTED** | Registry: `INDEPENDENTLY_VERIFIED` requires "a distinct external process — none exists"; sites say "0 independently verified." |
| 22 | SOC 2 / ISO 27001 / ISO 42001 certification | **UNSUPPORTED (disclaimed)** | `/not-yet`: "No auditor has examined this platform"; ISO 42001 card: "NOT ESTABLISHED." |
| 23 | Hardware / TEE attestation of CAIN's own nodes | **UNSUPPORTED (disclaimed)** | TEE card: "CAIN's own servers are not hardware-attested." |
| 24 | "Court-admissible WORM evidence" | **OUTDATED (withdrawn)** | Removed from served pages; the export verifier is real. |
| 25 | 72-hour soak (both) | **FAILED** | Registry: `C42-SOAK-72H`, `C42-SOAK-72H-MULTIREGION = FAILED`. |
| 26 | "`/fabric/frontier/*` live" (homepage) | **OUTDATED** | `/docs/current-state`: withdrawn 2026-10-01 (unauthenticated writes), returns 404. |
| 27 | "$1.13B / $1.35B valuation roadmap" | **NOT ON SERVED PAGES; STILL IN `llms.txt`** | Labelled "plans and claims, not measurements" in that file. |
| 28 | "948/1000 AAA insurance + Lloyd's/Munich Re" | **MISLEADING (withdrawn)** | Withdrawn in changelog but still in `llms.txt`; `/insurance` names insurers while disclaiming affiliation. |
| 29 | SLSA Level 3 supply-chain attestation | **OUTDATED** | Lingers only in `llms.txt`; no signed claim; no git remote. |

---

## 2. Registry status distribution (67 claims, signed)

| Status | Public label | Count |
|---|---|---|
| TESTED | SIMULATED | 26 |
| VERIFIED | LIVE VERIFIED | 16 |
| TESTED | IMPLEMENTED | 7 |
| VERIFIED | DISPOSABLE CLUSTER VERIFIED | 3 |
| UNVERIFIED | NOT ESTABLISHED | 3 |
| NOT_IMPLEMENTED | NOT ESTABLISHED | 3 |
| VERIFIED | LIVE + DISPOSABLE CLUSTER VERIFIED | 2 |
| SIMULATED | SIMULATED | 2 |
| FAILED | FAILED | 2 |
| BENCHMARKED | IMPLEMENTED | 1 |
| BENCHMARKED | SIMULATED | 1 |
| VERIFIED | OFFLINE VERIFIED | 1 |

**Independently verified: 0.**

---

## 3. Assessment

The public surface is **unusually honest for a pre-seed vendor** — it discloses the absence of certification, the absence of independent testing, the single-provider topology, the advisory default, and both failed soaks. That honesty is a genuine trust asset.

It is **undermined in three specific places**:
1. The "Now Live in Production" heading over self-labelled simulated/reference/hardware-free products.
2. The publication of a self-appraisal ($2.4M / $490k) as if it were evidence, when the same registry says nothing is independently verified.
3. Residual withdrawn claims still present in `llms.txt` and `/insurance`.

These are **discounts**, not catastrophes, because each is contradicted by the vendor's own more-honest pages. But a diligence reader anchors on contradictions.
