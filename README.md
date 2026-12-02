# WEFT-Forensics

> **STATUS (2026-12-02): `PARKED — FOLDED INTO weft-audit`.** See [`PARKED.md`](PARKED.md) for why this standalone track was parked and where its highest-value auditing benchmarks now live.

**Cross-Platform Sequencing-Error Forensics, Resolving the SBS5 Shared-Baseline Mystery via `NanoSeq`, cfDNA Dual-Anchor Forensics & DNA Repair Branching**

*Part of the broader [WEFT](https://github.com/ojr-projects/WEFT) (`v1.0.0`) research ecosystem. Initialized 2026-12-01 under the cross-model adversarial auditing Meta-Plan (`docs/META_PLAN.md`).*

---

## Overview
- **Portfolio Blueprint Score:** `8.2 / 10 (Seq-Error Lead: 8.9 / 10)` (see [`docs/BLUEPRINT.md`](docs/BLUEPRINT.md))
- **Stage-1 Engine (`CP0`–`CP1`):** Frozen `WEFT v1.0.0` binary + thin Python extractors (ZERO Rust forks in Stage 1)
- **Stage-2 Engine (`CP2+`, gated on `CP1` survival):** Shared `~/code/weft-core` crate + BAM `F1R2/F2R1` & `R1/R2` strand extractor, paired-end `5'↔3'` dual-anchor cfDNA mode, `u128` `L <= 150 bp`, homopolymer-boundary anchor, `--shape-subset` targeted mode
- **Primary Public Datasets:** NIST GIAB `HG002` (5 platforms: Illumina, Element AVITI, Ultima UG100, PacBio HiFi, ONT R10.4.1), Cancer GIAB `HG008`, FDA SEQC2 `HCC1395`, `NanoSeq` (Abascal 2021 Zenodo `4608828`), `PRJNA842499` (`Dnase1l3-/-` cfDNA), `FinaleDB`, `GSE71378` (Klenow/T4 vs ssDNA), `Petljak 2022 ΔUNG` (`PRJNA832427`), `Zou 2021`, `Kucab 2019`
- **Compute Policy:** Stage 1: Local for `NanoSeq`/Petljak/Zou/VCFs & `FinaleDB` BEDs (`<= 12T / 1h`). Multi-platform raw GIAB `HG002`/`HG008` BAM streaming (`> 15 GB`): **escalate to AWS spot box** (extract compact anchored TSVs on AWS, pull back only small TSVs!).

## Governance & Live State
- **Live Audit & Debt Status:** [`AUDIT_STATE.md`](AUDIT_STATE.md)
- **Master Roadmap & Kill Gates:** [`ROADMAP.md`](ROADMAP.md)
- **3-Way Locked Splits (`DEV` / `VAL_DEV` / `VAULT_FINAL`):** [`splits/SPLIT_PROTOCOL.md`](splits/SPLIT_PROTOCOL.md)
- **Implementer & Auditor Charters:** [`AGENTS.md`](AGENTS.md) (Neon) · [`CLAUDE.md`](CLAUDE.md) (Fable)
- **Running Audit Log:** [`docs/audit/AUDIT_LOG.md`](docs/audit/AUDIT_LOG.md)

## Target End-State (If Surviving `CP1`–`CP4`)
1. Technical Report (`paper/weft_forensics_technical_report.pdf`)
2. Development & Process Report (`paper/weft_forensics_process_report.pdf`)
3. Interactive GitHub Pages Showcase Site (`explainer/index.html`, linked from the master WEFT Hub)

*(If falsified at `CP1`, closes cleanly with an honest 1-page `KILL_REPORT.md`.)*

## License
MIT (see [`LICENSE`](LICENSE)).
