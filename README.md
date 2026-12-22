# FORM-20223: Complete Constructive Resolution of Open Problem 34

[![unsolved-science PR #5025](https://img.shields.io/badge/unsolved--science-PR%20%235025-blue)](https://github.com/Okidoki9903/unsolved-science/pull/5025) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542979.svg)](https://doi.org/10.5281/zenodo.25542979)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20223-informational.svg)](https://github.com/Okidoki9903/unsolved-science)

**Source:** A. Alrida Basheer, Katy D. Ahmad, and Rozina Ali,
"On Some Open Problems About n-Cyclic Refined Neutrosophic Rings And Number Theory",
*Journal of Neutrosophic and Fuzzy Systems* (JNFS), Vol. 3, No. 2, pp. 37–42 (2022),
DOI `10.54216/jnfs.030204`.

**Target Problem (Open Problem 34):**
> Find an algorithm to solve a system of linear $`n`$-cyclic refined neutrosophic algebraic equations.

## Contents

- `CRNRLinearSystems.lean` — Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization of the complete constructive algorithm, Farkas inconsistency dichotomy, full affine solution-space parameterization, uniqueness characterization, spectral DFT decoupling, and concrete modular/semisimple instances.
- `lean-toolchain` — Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable stdlib-only Python verification harness running 720 randomized exact-arithmetic CRNR system tests (over $`\mathbb{Q}`$, modular $`\mathbb{F}_2`$, modular $`\mathbb{F}_3`$, and semisimple $`\mathbb{F}_5`$), 40 DFT decoupling tests, static hygiene audit, and Lean 4 kernel compilation + axiom check.
- `REPORT.md` — Full mathematical exposition, theorem index, and verification summary.

## Quick Verification

```bash
python verify_all.py
```

Expected output ends with `ALL CHECKS PASSED`.

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542979](https://doi.org/10.5281/zenodo.25542979)
- **Concept DOI (all versions):** [10.5281/zenodo.25542978](https://doi.org/10.5281/zenodo.25542978)
- **Zenodo Record:** https://zenodo.org/record/25542979
