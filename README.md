# Beyond Kitaev's Free-Fermion Paradigm: Three Infinite Families of Exactly Solvable Interacting Gauge Liquids and Zero-Disorder Code–Chord Models

**Authors:** Yuanji Ma and Binglin Liu  
**Corresponding author:** Yuanji Ma  
**Affiliation:** State Key Laboratory of Precision Spectroscopy, East China Normal University, Shanghai 200241, China  
**Zenodo Preprint DOI:** [`10.5281/zenodo.25570851`](https://doi.org/10.5281/zenodo.25570851)

This repository hosts the complete preprint (35-page PDF, self-contained LaTeX source, and arXiv AutoTeX submission archive), the deterministic Python exact-diagonalization / Bethe-ansatz / Lanczos verification suite, and the complete, standalone, axiom-free **Lean 4 (`v4.16.0`)** formal verification library (`Init`-only, **zero Mathlib dependency**, **zero `sorry`**, **zero `native_decide`**).

---

## Repository Contents

| File | Description |
| --- | --- |
| [`beyond_kitaev_interacting_gauge_liquids.pdf`](beyond_kitaev_interacting_gauge_liquids.pdf) | Final compiled 35-page preprint PDF (5 vector figures, 5 tables, 36 references) |
| [`arxiv_beyond_kitaev_upload.tar.gz`](arxiv_beyond_kitaev_upload.tar.gz) | Complete arXiv AutoTeX submission archive (`main.tex`, `main.bbl`, `references.bib`, 5 vector PDF figures, plus `anc/lean_formalization/` and `anc/scripts/`) |
| [`lean_formalization_v4.16.0.tar.gz`](lean_formalization_v4.16.0.tar.gz) | Standalone **Lean 4 (`v4.16.0`)** formalization (`Init`-only, zero Mathlib, 7 library modules + root, 11,738 lines, 732 theorems/lemmas, 65 `#print axioms` audits) |
| [`numerical_verification_scripts.tar.gz`](numerical_verification_scripts.tar.gz) | Deterministic zero-cache Python (`NumPy`/`SciPy`/`Matplotlib`) exact-diagonalization, Bethe-root, Lanczos, and publication figure-generation scripts |
| [`LICENSE`](LICENSE) | Dual license (MIT for Lean 4 formalization & Python verification code; CC BY 4.0 for the manuscript PDF and LaTeX source) |

---

## Manuscript Highlights

**Subject Areas:** `cond-mat.str-el` (Primary); `math-ph`, `quant-ph` (Cross-list)

We break the free-fermion barrier of Kitaev-type static $`\mathbb{Z}_2`$ lattice gauge models via three structurally distinct infinite families of strongly interacting, non-perturbatively solvable quantum many-body models, rigorously proved analytically, certified by full-space exact diagonalization (ED) and Bethe-ansatz/Lanczos benchmarks to $`10^{-13}`$–$`10^{-16}`$, and **fully kernel-verified in Lean 4 (`v4.16.0`)**:

1. **Family I — Gauge-Covariant Exact Richardson–Kitaev Interacting Superconducting Spin-Orbital Liquids ($`H_{\mathrm{RK}}^{(2m,G)}`$)**:
   - Defined on any $`2m`$-edge-colorable graph $`G`$ in arbitrary dimension (2D square/honeycomb, 3D octahedron/diamond/cubic, non-planar Vizing class-2 Petersen graphs, 4D hypercubes $`Q_4`$, hyperbolic lattices).
   - Time-reversal-conjugate spin-orbital hopping $`h_\downarrow(\hat{u}) = -h_\uparrow(\hat{u}) = h_\uparrow^*(\hat{u})`$ renders the collective singlet pairing operator $`\sum_i \Delta_i^\dagger`$ unitarily invariant across all static $`\mathbb{Z}_2`$ flux sectors $`W = \{W_p\}`$, yielding exact arbitrary-$`N_p`$ nonlinear Richardson Bethe eigenstates and commuting Cambiaggio–Rivas–Saraceno / Gaudin integrals $`\{R_k\}`$ under arbitrarily strong four-fermion pairing $`g`$ and Zeeman field $`h_z`$.
   - Exact global fermion-parity locking, zero-unpaired topological odd-sector blocking (with re-entrant Zeeman flux switching), universal girth-governed BCS–BEC vison softening $`\Delta E_{\mathrm{vison}}(g) \propto \Delta\mathrm{Tr}[h_\uparrow^{\ell_{\mathrm{even}}}]/g^{\ell_{\mathrm{even}}-1}`$, and the **exact closed-form BEC amplitude**
     ```math
     \mathcal{C}_4(N, N_p) = \frac{16\, N_p(N - N_p)\bigl[(5N - 6)N_p(N - N_p) - N^2(N - 1)\bigr]}{N^4 (N - 1)^2 (N - 2)(N - 3)}.
     ```
   - At half-filling, $`\mathcal{C}_4(2k, k) = \frac{1}{(2k-1)^2(2k-3)} > 0`$ ($`\forall k \ge 2`$) proves an **interacting BEC Lieb $`\pi`$-flux stability theorem**, while away from half-filling $`\mathcal{C}_4`$ reverses sign across the **universal golden-ratio critical filling** $`f_c = \frac{5 \pm \sqrt{5}}{10} \approx 0.2764, 0.7236`$, driving a first-order interaction-induced $`0`$-flux to $`\pi`$-flux topological phase transition ($`g_c = 0.3177`$ at $`N_p = 5`$ on the $`2.81 \times 10^{14}`$-dimensional 2D $`4 \times 4`$ torus).

2. **Family II — Strictly Local Orthogonal Cross-Weave Bethe-Ansatz XXZ Kitaev Liquids ($`H_{\mathrm{CW\text{-}XXZ}}^{(G)}`$)**:
   - 100% strictly nearest-neighbor $`D`$-dimensional ($`D \ge 2`$) lattices with mutually commuting orthogonal four-fermion interacting wire Hamiltonians ($`[H_\alpha, H_\beta] = 0`$) coupled through shared higher-dimensional static $`\mathbb{Z}_2`$ plaquette fluxes $`W_p`$ and admitting exact inter-wire capacitive charging $`\sum_{\ell,\ell'} U_{\ell\ell'} N_\ell N_{\ell'}`$.
   - Exact reduction within every flux sector to flux-twisted 1D Bethe-ansatz XXZ rings at anisotropy $`\Delta_\alpha = V_\alpha / J_\alpha`$, unconditional half-filling $`\pi`$-flux ground-state selection via the exact Peierls–Jordan–Wigner identity $`(-i)^{2k}(-1)^{k-1} = -1`$, and interaction-driven exponential collapse of the higher-dimensional vison gap from $`O(1/L)`$ to $`O(e^{-L/\xi})`$ across the 1D Mott–BKT transition at $`\Delta_\alpha = 1`$.

3. **Family III — Gauged Code–Chord Duality and Analytic Krylov Complexity Without Disorder ($`H_{\mathrm{CC}}(C, \Omega, \mathcal{Z})`$)**:
   - Deterministic, uniform-sign, **zero-disorder** Pauli-string Hamiltonians constructed from parity-check matrices of classical binary linear codes $`C = [M, k_{\mathrm{code}}, d_{\min}]`$ (including Extended Binary Golay $`[24, 12, 8]`$, Even BCH $`[31, 15, 8]`$, and 10-qubit Extended BCH $`[31, 11, 11]`$ protecting $`K = 5`$ exact Lanczos steps $`b_1, \dots, b_5`$ and five vanishing odd moments $`\mu_1 = \mu_3 = \mu_5 = \mu_7 = \mu_9 = 0`$ to $`6.66 \times 10^{-15}`$ alongside chaotic GUE statistics $`\langle r \rangle = 0.5975`$).
   - Complete symplectic-radical classification $`\mathcal{Z} = V \cap V^{\perp_\Omega}`$ separating genuinely non-isospectral topological flux sectors from trivial spectator degeneracies, exact character orthogonality, sharp quotient-code sector universality for $`m < \bar{d}_{\min}`$, and closed-form syzygy-flux splitting for $`m \ge \bar{d}_{\min}`$ (certified concretely on Radical Golay and Sharp-Threshold Radical Golay with $`\bar{d}_{\min} = 4 < d_{\min} = 8`$).

---

## Machine-Checked Lean 4 (`v4.16.0`) Formal Verification

The archive [`lean_formalization_v4.16.0.tar.gz`](lean_formalization_v4.16.0.tar.gz) (also bundled under `anc/lean_formalization/` inside `arxiv_beyond_kitaev_upload.tar.gz`) contains the complete, self-contained **Lean 4 (`v4.16.0`)** formalization relying **strictly on Lean's core `Init` library (zero `Mathlib` dependency)**:

- **7 library modules** + root import file `BeyondKitaev.lean` (**11,738 lines**, **732 proved theorems and lemmas**)
- **65 headline declarations** audited mechanically via `#print axioms` in `BeyondKitaev/AxiomAudit.lean`
- **0** errors, **0** compiler warnings (`autoImplicit = false`, `relaxedAutoImplicit = false`)
- **0** `sorry`, **0** `admit`, **0** custom `axiom`, **0** `native_decide`, **0** `unsafe` / `partial` / `implemented_by` / `extern`
- Depends exclusively on Lean 4's standard logical foundations `{propext, Classical.choice, Quot.sound}` (zero `sorryAx`, zero `Lean.ofReduceBool`).

| Lean 4 Module | Lines | Theorems / Lemmas | Core Verified Results |
| --- | ---: | ---: | --- |
| `BeyondKitaev/Algebra.lean` | 837 | 119 | Exact $`\mathbb{Z}[i]`$, `CField` / `InvField`, Arnold / CYBE partial-fraction identity |
| `BeyondKitaev/CliffordAlgebra.lean` | 662 | 35 | Exact $`\mathbb{Z}[i]`$ Majorana word algebra, $`D_i^2 = +1`$, $`D_i^\dagger = D_i`$, bond-link rewrite, $`[W_p, \mathcal{O}_{\mathrm{mat}}] = 0`$ |
| `BeyondKitaev/RichardsonKitaev.lean` | 1,353 | 42 | Gauge-covariant pairing invariance, topological parity blocking, 1-, 2-, and arbitrary-$`M`$-pair Richardson Bethe eigenstates, Gaudin commutators, Dicke-Casimir eigenvectors, closed-form $`\mathcal{C}_4(N, N_p)`$, BEC Lieb $`\pi`$-flux theorem, golden-ratio sign dichotomy |
| `BeyondKitaev/CrossWeaveXXZ.lean` | 2,491 | 113 | Orthogonal-flavor commutation $`[H_\alpha, H_\beta] = 0`$, shared flux commutation $`[W_p, H_{\mathrm{CW}}] = 0`$, wire $`\mathbb{Z}_2`$ holonomy reduction, universal half-filling $`\pi`$-flux sign $`(-i)^{2k}(-1)^{k-1} = -1`$, capacitive charging commutation, 1- and 2-magnon twisted XXZ Bethe ansatz |
| `BeyondKitaev/CodeChordDuality.lean` | 4,045 | 292 | $`\mathbb{F}_2^{2n}`$ symplectic Pauli algebra, syzygy vanishing for $`m < d_{\min}`$, exact $`\mu_2, \mu_4, \mu_6`$, 3-step Stieltjes–Hankel Lanczos $`b_1, b_2, b_3`$, symplectic radical $`\mathcal{Z}`$, character orthogonality, quotient-code invariance & syzygy-flux splitting |
| `BeyondKitaev/CodeCertificates.lean` | 2,247 | 131 | Pure-kernel (`decide` / `rfl`, zero `native_decide`) exhaustive certificates for Hamming $`[8,4,4]`$, Extended Binary Golay $`[24,12,8]`$ (all 4,095 codewords), Radical Golay ($`\mu_4 = \frac{13}{6} + \frac{17}{36}w_1 w_2`$), Extended BCH $`[31,11,11]`$ (all 2,047 codewords), and Sharp-Threshold Radical Golay ($`\bar{d}_{\min} = 4`$) |
| `BeyondKitaev/AxiomAudit.lean` | 96 | 0 (65 audits) | Automated `#print axioms` verification across all 65 headline declarations |
| `BeyondKitaev.lean` | 7 | 0 | Root library import |

### Reproduce the Lean 4 Build & Axiom Audit

Requires only `elan` / Lean 4 (`v4.16.0`) — no `Mathlib` download required:

```bash
tar -xzf lean_formalization_v4.16.0.tar.gz
cd lean_formalization
lake build
lake env lean BeyondKitaev/AxiomAudit.lean
```

### Reproduce Numerical Exact-Diagonalization & Figure Benchmarks

Requires Python 3.10+ with `numpy`, `scipy`, and `matplotlib`:

```bash
tar -xzf numerical_verification_scripts.tar.gz
python -B scripts/verify_original_beyond_kitaev.py
python -B scripts/stress_test_edge_cases.py
python -B scripts/beyond_kitaev_factory.py
python -B scripts/verify_evolved_beyond_kitaev.py
```

---

## Citation (BibTeX)

```bibtex
@misc{MaLiu2026BeyondKitaev,
  author       = {Ma, Yuanji and Liu, Binglin},
  title        = {Beyond Kitaev's Free-Fermion Paradigm: Three Infinite Families of Exactly Solvable Interacting Gauge Liquids and Zero-Disorder Code--Chord Models},
  year         = {2026},
  month        = dec,
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25570851},
  url          = {https://doi.org/10.5281/zenodo.25570851},
  note         = {Preprint with standalone Lean 4 (v4.16.0, Init-only, zero sorry) formal verification and Python exact-diagonalization suite; GitHub: https://github.com/kikinnn2024/beyond-kitaev-interacting-models}
}
```

---

## Transparency & AI-Assistance Disclosure

In accordance with transparent scientific practice, AI-assisted mathematical exploration, Lean 4 formalization, numerical verification, and manuscript-drafting tools were used during the development of this work. All mathematical proofs, Lean 4 formalizations, `#print axioms` kernel audits, numerical exact-diagonalization benchmarks, and literature citations were systematically audited and verified for logical soundness, zero `sorry`, and zero custom axioms; the authors take full responsibility for the accuracy of the entire manuscript and all accompanying code.

## License

- **Lean 4 formalization & Python verification code (`lean_formalization_v4.16.0.tar.gz`, `numerical_verification_scripts.tar.gz`, and `anc/` sources):** MIT License (see [`LICENSE`](LICENSE)).
- **Manuscript PDF & LaTeX sources (`beyond_kitaev_interacting_gauge_liquids.pdf` and manuscript TeX/figures in `arxiv_beyond_kitaev_upload.tar.gz`):** Creative Commons Attribution 4.0 International (CC BY 4.0).
