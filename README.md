# ALP-ttbar Toy MC v3.3 — Pre-Registration

**Measured-Quantity Fit Term Under Toy Pile-Up**

- DOI: [10.5281/zenodo.24738080](https://doi.org/10.5281/zenodo.24738080)
- Predecessor: [10.5281/zenodo.24694717](https://doi.org/10.5281/zenodo.24694717) (v3.2 post-registration)
- Date: 2026-12-02
- Author: W. S. Paik (Independent Researcher, Auckland, New Zealand)

## Question

v3.2 refuted its central prediction: under a toy pile-up overlay the full material tag
degraded less than λ_pos-only trimming (D_full − D_pos = −0.0206 at μ_PU = 200, negative in
all 50 seeds). The frozen simulator computes the longitudinal fit term Δχ²_L from the
**true** vertex position, while λ_pos uses the **measured** position. v3.2 reported this as a
plausible contributing factor, not an established cause. v3.3 tests it directly.

## Design (fixed before the run)

A non-frozen wrapper (`fitterm_v33.py`) calls the unchanged frozen `compute_dchi2_endcap()`
with the true z replaced by the measured, pile-up-smeared z_m,PU. The v3.2 overlay is otherwise
unchanged. Four arms run on the same seeds, samples and pile-up random numbers:

| Arm | Δχ²_L input | Overlay | Role |
|-----|-------------|---------|------|
| T | true z | v3.2 overlay | control (unchanged v3.2 function) |
| I | true z | v3.2 overlay | identity check, must equal T (gate G0) |
| M | measured z_m,PU | v3.2 overlay incl. fit noise (v3.2 τ0) | **primary** |
| M0 | measured z_m,PU | no fit noise | sensitivity |

Overlay axis: x = s·μ_PU ∈ {0, 25, 50, 100, 200, 400} (the single axis the v3.2 overlay depends on).

| ID | Tier | Criterion |
|----|------|-----------|
| G0 | Gate | arm I == arm T exactly (all seeds, all x, all fields) |
| G1 | Gate | arm T reproduces all archived v3.2 per-seed rows (rel. 1e-9; thresholds identical; mean R_UL(0) = 1.0374) |
| P1 | Core | mean[D_full^M(200) − D_full^T(200)] > 0.01 |
| P2 | Core | mean[D_full^M(200) − D_pos(200)] > 0.01 |
| P3 | Core | R_UL^M(0) > 1 (full tag still gives the better toy UL proxy at x = 0) |
| P4 | Secondary | R_UL^M non-increasing in x (step tolerance 0.0005) |
| P5 | Secondary | R_UL^M(400) < 1 |
| P6 | Diagnostic | overlap^M(200) < 10% |
| P7 | Diagnostic | mean[med^M(200) / med^M(0)] ≥ 0.90 |
| P8 | Diagnostic | mean[D_full^M0(200) − D_pos(200)] > 0.01 |

P1 and P2 compare relative degradation (each method against its own x = 0 value); the absolute
ordering of the two methods at each x is given by R_UL^M(x) (P4, P5), not by the Core verdict.

Verdict: NOT EVALUATED if a gate fails; INDETERMINATE if any Core metric is non-finite;
NOT SUPPORTED if P1 is refuted; SUPPORTED if P1–P3 are all confirmed; PARTIAL otherwise.

## Pre-freeze checks (disclosed)

- Phase 1 on the registered seeds (arms T and I only): G0 PASS (0 mismatches);
  G1 PASS (500/500 v3.2 rows, maximum relative deviation 0, mean R_UL(0) = 1.0374).
  Results in `v33_prefreeze_closure.json`. **No output of arms M or M0 on the registered seeds exists.**
- Smoke test on unregistered seed i = 0, all arms: PASS (pass/fail only, no metrics shown).
- Decision-logic tests on synthetic inputs: 26/26 passed (including a zero x = 0 median in the
  P7 ratio, which gives P7 NOT EVALUABLE without stopping the run).

## Possible implications for LHCb (hypotheses, not tested here)

Neither v3.2 nor v3.3 is calibrated to an LHCb operating regime. In Upgrade I, where pile-up is
comparatively low, a position-only tag might be a cheap approximation (about 3.7% in the UL proxy
at the weakest v3.2 overlay, as in v3.1). In Upgrade II, per-track timing might suppress the
pile-up that degrades a vertex-based fit; testing this needs a timing-aware overlay built on a
measured-quantity fit term. v3.3 measures the low-pile-up gap R_UL^M(0) with a measured fit term
for the first time (see PDF §8.2).

## Contents

```
├── ALP-ttbar_Toy-MC_v3.3_Pre-Registration_Measured-Quantity-Fit-Term-Under-Toy-Pile-Up_2026-12-02.pdf
├── README.md
├── run_v33_prereg.py          (registered runner: --closure, --smoke)
├── fitterm_v33.py             (measured-quantity fit-term wrapper, non-frozen)
├── generate_v33_prereg.py     (this pre-registration PDF)
├── v33_prefreeze_closure.json (Phase 1 gate results, arms T and I only)
├── run_v32_prereg.py          (unchanged v3.2 runner, MD5 c6b7c539ffcaa6fa348953913330dfe4)
├── pileup_v32.py              (unchanged v3.2 overlay, MD5 86c676c5600ce758d711be87b880bb4a)
├── v32_prereg_per_seed.csv    (archived v3.2 per-seed reference, MD5 79950becaef018b35be41a5cea174c26)
└── frozen/                    (MD5-verified, unchanged since v3.0)
    ├── endcap_sim.py          (MD5: 7daa81b2723a1c13df68ee69b428c2d0)
    ├── mtag_v24.py            (MD5: 39451a2189d71ec4a9d5990eacb54c6e)
    └── mtag_v22.py            (MD5: a687701efe4476a999e27b32341c8c39)
```

## Reproducing

```bash
pip install numpy scipy reportlab matplotlib
python run_v33_prereg.py --closure   # gates only, arms T and I (~5 min on 2 cores)
python run_v33_prereg.py             # full registered run, only after Zenodo publication (~10 min)
```

PDF generation requires the DejaVu Sans fonts.

## PDF SHA-256

Regenerating the PDF locally may give a different hash (embedded timestamps, font paths).

```
009c4e07ee01303ac582f6b141ca1eb09f241823b4e304889241c0db0d754a1a
```
