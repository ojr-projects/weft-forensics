# Master Roadmap & Kill-Gate Registry — `WEFT-Forensics`

> **STATUS (2026-12-02): `PARKED — FOLDED INTO weft-audit`.** See [`PARKED.md`](PARKED.md) for why this standalone track was parked and where its highest-value auditing benchmarks now live.

> **State at 2026-12-01 (Read This First After Restart or Compaction):**
> - **Phase:** Initial repository scaffold complete (`CP0` not yet started).
> - **AUDIT_DEBT:** `GREEN` (see `AUDIT_STATE.md`).
> - **Frozen Foundation Binary:** `/home/oliver/code/WEFT/rust/target/release/weft` (`v1.0.0`, read-only).
> - **Shared Reference Cache:** `/home/oliver/data/weft_shared/` & `/home/oliver/code/WEFT/data/` (check before downloading anything!).
> - **Standing Rule:** Zero CRISPR real-data analyses. Local ceiling `<= 12T / 1h` (escalate larger jobs to AWS EC2 spot).

---

### Post-Chimera `CP0` / `CP1` Restructure (2026-12-01)
- **Prune High-Confounder Retrospective Human cfDNA From `CP1`:** Drop retrospective human **`FinaleDB` cancer-vs-healthy** from `CP1` completely (high risk of null within-study `dd` + mappability vs-background trap, exactly as seen in `weft-chimera` `GSE292750`). Only evaluate human `FinaleDB` in Stage 2 if murine `Dnase1l3-/-` (`PRJNA842499`) first clears `> 5%` excess KL beyond 4-mers!
- **Razor-Sharp 4-Arm `CP1`:** (1) **`NanoSeq` Shared-Baseline Verdict** (local `< 1 GB`, answers WEFT v1 mystery immediately!), (2) **GIAB `HG002` NIST Tier-1 (`umap k50 == 1.0` + RepeatMasker/homopolymer stratified) multi-platform FP vs TP + `F1R2/F2R1` + `DeepVariant` GQ residual audit** (stream raw BAMs on AWS spot; pull compact TSVs), (3) **Murine `Dnase1l3-/-` vs WT (`PRJNA842499`)** (genetic KO in identical kit), and (4) **`Petljak ΔUNG` (`PRJNA832427`) strictly via pre-registered 9-pair `--shape-subset`** (never an underpowered 435-pair scan!).
- **`CP0` Lock:** Enforce `umap k50 == 1.0` + NIST high-conf BED + repeat matching + 1-line 3-mer baseline + exact `MDE_80%` on `Petljak ΔUNG` + live URL/throughput verification in `CP0`.

---

## Stage 1 — Zero-Rust Fast-Kill Funnel (`CP0` → `CP1`)

### Checkpoint `CP0` — Design, 3-Way Locked Splits & Real-Genome Null-Oracle Lock
- [ ] Populate & SHA256-hash `splits/SPLIT_PROTOCOL.md` (`DEV` / `VAL_DEV` / `VAULT_FINAL`) **before inspecting any positive discovery data**.
- [ ] Verify shared local references (`/home/oliver/data/weft_shared/`) and stage minimal Stage-1 datasets (`<= 15 GB` local scratch; escalate larger downloads to AWS).
- [ ] Build & run the **real-genome exchangeable null panel + oracle-fail tests**:
  - Cross-batch `FinaleDB` Healthy A vs Healthy B (MUST FAIL — proving power to detect batch/end-repair artifacts!), within-cohort healthy splits & GIAB TP splits (`FWER <= 0.05`, `λ ∈ [0.95, 1.05]`), and GIAB TP `F1R2 vs F2R1` (`0` false calls).
- [ ] Benchmark trivial baseline + comparator positive control (`docs/DEV_INSIGHTS.md` §3.5).
- [ ] **HALT (`AUDIT_DEBT = RED`):** Commit named `CP0` snapshot, write `docs/audit/HANDOFF_CP0.md`, and wait for Claude Fable audit + O.J.R. triage before touching real positive data.

### Checkpoint `CP1` — 48-Hour Real-Data Kill-Gate Smoke Panel (`DEV` Split Only)
- [ ] Execute Stage-1 smoke tests using **Frozen `WEFT v1.0.0` binary + thin Python extractors (ZERO Rust forks in Stage 1)**:
1. **`NanoSeq` Shared-Baseline Verdict:** Binary resolution of WEFT v1's 6 universal SBS5 pairs (`NanoSeq` vs GIAB FPs vs `F1R2/F2R1`).
2. **5-Platform GIAB `HG002` FP vs TP + `DeepVariant` GQ Audit:** Recover known AVITI/Ultima/ONT artifacts + measure pure order-2/3 signal.
3. **`Dnase1l3-/-` (`PRJNA842499`):** Recover `5' CC` depletion at FWER `< 1e-3` & measure % excess KL beyond 4-mers.
4. **`Petljak ΔUNG` (`PRJNA832427`):** Pre-registered targeted test of PCAWG's 9 `SBS2 vs SBS13` `+2..+7` pairs with exact MDOR power CI.
- [ ] Evaluate every pre-registered Hard Kill Criterion in `docs/BLUEPRINT.md` honestly (zero moving goalposts!).
- [ ] **HALT (`AUDIT_DEBT = RED`):** Commit named `CP1` snapshot, write `docs/audit/HANDOFF_CP1.md`, and obtain Go / Pivot / Kill sign-off from O.J.R. + Claude Fable.
  - *If KILLED:* Write 1-page `KILL_REPORT.md` and archive cleanly.
  - *If GO:* Unlock Stage 2 below.

---

## Stage 2 — Specialized Engine & Full Discovery (`CP2` → `CP3`, Survivors Only)

### Checkpoint `CP2` — Core Engine Build & Sibling-Mode Parity
- [ ] Implement/pin Stage-2 engine: **Shared `~/code/weft-core` crate + BAM `F1R2/F2R1` & `R1/R2` strand extractor, paired-end `5'↔3'` dual-anchor cfDNA mode, `u128` `L <= 150 bp`, homopolymer-boundary anchor, `--shape-subset` targeted mode**.
- [ ] Verify `< 1e-8` numerical parity against Python reference, sibling-mode consistency across all test modes, and E6 multi-screen real-genome BH calibration.
- [ ] **HALT (`AUDIT_DEBT = RED`):** Write `docs/audit/HANDOFF_CP2.md` before launching full discovery sweeps.

### Checkpoint `CP3` — Full `DEV` + `VAL_DEV` Discovery, Comparators & Power Certificates
- [ ] Run full discovery & comparator benchmarks on `DEV` + `VAL_DEV` (escalating `> 12T × 1h` / `> 10 GB` VRAM / `> 15 GB` data jobs to AWS spot).
- [ ] Generate Fisher power / `MDE_80%` certificates and confounder ablations; verify zero hard-coded branches and purge all stale claims from `ROADMAP.md`.
- [ ] **HALT (`AUDIT_DEBT = RED`):** Write `docs/audit/HANDOFF_CP3.md`. **DO NOT unseal `VAULT_FINAL` until `CP3` clears!**

---

## Stage 3 — `VAULT_FINAL` Confirmation & Release Trio (`CP4` → Master Hub)

### Checkpoint `CP4` — Single-Shot `VAULT_FINAL` Confirmation + Sense & Equation Audit
- [ ] Freeze binary/parameters, tag pre-release, and run **once** on untouched `VAULT_FINAL`.
- [ ] Draft the **3-Artifact Release Trio**:
  - [ ] Technical Report (`paper/weft_forensics_technical_report.pdf` + `manuscript.tex` / `manuscript.md` / `tables.md`)
  - [ ] Development & Process Report (`paper/weft_forensics_process_report.pdf` + `process_report.tex`)
  - [ ] Interactive GitHub Pages Showcase Site (`explainer/index.html` + `.github/workflows/pages.yml`, verifying every Methods equation against code)
- [ ] **HALT (`AUDIT_DEBT = RED`):** Final Sense Audit, figure-to-artifact numerical check, and equation-to-code audit via `docs/audit/HANDOFF_CP4.md`.
- [ ] Tag `v1.0.0`, deploy GitHub Pages, and register link in the master `WEFT` Hub!

---

## Changelog
- **2026-12-01:** Initialized repository from `WEFT/adventures/META_PLAN.md` & `docs/BLUEPRINT.md` (`CP0` ready).
- **2026-12-01 (Post-Chimera Update):** Added 6 universal `META_PLAN.md` §3.7 safeguards (`CP0` `N`/`MDE_80%`, mappability/repeat/3-mer baselines, anti-saturation geometric gate, live download check, first-line vault guard) + track-specific `CP0`/`CP1` restructures.
