# Beigi–Shor–Whalen (2011): The Quantum Double Model with Boundary

## Citation

- **Title:** *The Quantum Double Model with Boundary: Condensations and Symmetries*
- **Authors:** Salman Beigi, Peter W. Shor, and Daniel Whalen
- **Journal:** *Communications in Mathematical Physics* **306**(3), 663–694 (2011)
- **DOI:** `10.1007/s00220-011-1294-x`
- **arXiv ID:** `arXiv:1006.5479` (`arXiv:1006.5479v5 [quant-ph]`, manuscript dated June 5, 2019)
- **URLs:**
  - Abstract: <https://arxiv.org/abs/1006.5479>
  - Full-text PDF (saved locally as `paper.pdf`): <https://arxiv.org/pdf/1006.5479>

---

## Model Overview & Key Physical Assumptions

Beigi, Shor, and Whalen (2011) extend Kitaev's non-abelian quantum double model $D(G)$ for a finite group $G$ from closed orientable surfaces to a half-plane $\Lambda$ with a gapped boundary $\partial\Lambda$, classify which bulk anyons condense at the boundary, and apply the folding trick to study domain walls and braided tensor equivalences $\mathcal{Z}(G) \simeq \mathcal{Z}(G')$:

1. **Bulk Quantum Double $D(G)$ on a Directed Square Lattice (Secs. 2–3, Figs. 1–2):**
   - Each edge of the oriented square lattice $\Lambda$ carries the group-algebra Hilbert space $\mathbb{C}[G]$ with orthonormal basis $\{|g\rangle : g \in G\}$, where reversing an edge orientation maps $|g\rangle \mapsto |g^{-1}\rangle$.
   - Single-edge left/right shift operators $L_+^g = \sum_{h\in G}|gh\rangle\langle h|$, $L_-^g = \sum_{h\in G}|hg^{-1}\rangle\langle h|$ and projection operators $T_+^h = |h\rangle\langle h|$, $T_-^h = |h^{-1}\rangle\langle h^{-1}|$ assemble into bulk vertex gauge transformations $A_v^g = \prod_{l \text{ out of } v} L_{+,l}^g \prod_{l \text{ into } v} L_{-,l}^g$, bulk star projectors $A_v = \frac{1}{|G|}\sum_{g\in G} A_v^g$, and plaquette holonomy projectors $B_p = B_s^e$ ($s=(v,p)$), giving $H_0 = -\sum_{v\notin\partial\Lambda} A_v - \sum_p B_p$.
   - Elementary bulk excitations correspond to irreducible representations $(\overline{a}, \pi)$ of $D(G)$ (simple objects of $\mathcal{Z}(G)$), indexed by a conjugacy class $\overline{a} \subseteq G$ (magnetic flux) and an irrep $\pi$ of the centralizer $Z(a)$ (electric charge), created at endpoints of open ribbon operators $F_\xi^{h,g}$ (Sec. 3.2, Fig. 3, Eqs. (7)–(15)).

2. **Untwisted Subgroup Boundary $(K, 1)$ (Sec. 4, Fig. 4, Eq. (16)):**
   - Boundary edges on $\partial\Lambda$ are restricted to $\mathbb{C}[K] \subseteq \mathbb{C}[G]$ for a subgroup $K \subseteq G$ via the edge projector $T_l^K = B_s^K = \sum_{k\in K} T_{+,l}^k$, while boundary vertices carry the subgroup-averaged gauge projector $A_v^K = \frac{1}{|K|}\sum_{k\in K} A_v^k$.
   - All bulk and boundary terms in $H_{G,K} = H_0 + H_b$ ($H_b = -\sum_{v\in\partial\Lambda} A_v^K - \sum_{l\in\partial\Lambda} T_l^K$) are mutually commuting Hermitian projectors.
   - Ribbon operators commuting with $A_{s_0}^K$ and $B_{s_0}^K$ form the boundary-commuting subalgebra $\mathcal{C}_\xi$ spanned by $T^{k,g} = \sum_{l\in K} F_\xi^{lkl^{-1}, lg^{-1}}$ (Eq. (17), Prop. 4.1). Acting on the ground state $|\psi_K\rangle$, they generate the condensation $D(G)$-module $\mathcal{A}(K)$ (a Lagrangian algebra in $\mathcal{Z}(G)$) with character (Eq. (19)):
     $$\chi_{\mathcal{A}(K)}(hg^*) = \frac{1}{|K|}\,\delta_{gh,hg}\sum_{x\in G}\delta_{xgx^{-1}\in K}\,\delta_{xhx^{-1}\in K}.$$
   - An anyon $(\overline{a},\pi)$ condenses at the boundary if and only if its multiplicity $n_{(\overline{a},\pi)}(K) = \langle \chi_{(\overline{a},\pi)}, \chi_{\mathcal{A}(K)}\rangle > 0$.

3. **Cocycle-Twisted Boundary $(K, \varphi)$ (Sec. 5, Figs. 5–7, Eqs. (21)–(31)):**
   - Generalizing Sec. 4, a normalized 2-cocycle $\varphi \in H^2(K, \mathbb{C}^\times)$ (Eq. (21), Lemma 5.1) modifies boundary vertex operators $\widetilde{A}_v^k$ across alternating solid and dotted boundary edges (Figs. 5–6) and yields the twisted condensation algebra $\mathcal{A}(K,\varphi)$ (Props. 5.1–5.2, Thm. 5.1 Eq. (31), Remark 5.4), which classifies all maximal indecomposable separable commutative (Lagrangian) algebras of $\mathcal{Z}(G)$ (Davydov [6]).

4. **Domain Walls, Folding, and Symmetries (Sec. 6, App. A–B):**
   - Folding a domain wall between $D(G)$ and $D(G')$ produces a boundary of $D(G \times G')$ labeled by $(U, \varphi)$ with $U \subseteq G \times G'$ and $\varphi \in H^2(U, \mathbb{C}^\times)$. For $G = \mathbf{F}_q^+ \rtimes \mathbf{F}_q^\times$ (Thm. 6.1), a twisted domain wall induces a nontrivial braided auto-equivalence permuting a chargeon $C$ and a fluxion $F$ (for $q=2$, $e \leftrightarrow m$ in $D(\mathbb{Z}_2)$; for $q=3$, $C \leftrightarrow F$ in $D(S_3)$).

---

## Mapping Between `paper.pdf` and `boundary_condensation.weyl`

| Paper Location | Paper Content | Declaration / Claim / Check in `boundary_condensation.weyl` |
|---|---|---|
| Sec. 2 (Eqs. (1)–(6)) | Drinfeld double $D(G)$, irreps $(\overline{a},\pi)$, characters, modular $(S,T)$ matrices, Verlinde fusion, $S_3$ 8-anyon table | `given 𝒞 : topological order D(G)`, `claim ∂Λ condenses 𝒜(K) : Lagrangian algebra of 𝒞`, and `Ribbon(G)` `solve` using $S, T, \Omega$ |
| Sec. 3.1 (Figs. 1–2) | Oriented square lattice $\Lambda$, $\mathbb{C}[G]$ edge basis, shift & projector operators $L_\pm^g, T_\pm^h$, star $A_v^g, A_v$, plaquette $B_p$, bulk $H_G$ | `given Λ`, `given |g⟩ : basis of ℂ[G] on edges(Λ)`, `define L₊^g, L₋^g, T₊^h, T₋^h, A_v^g, A_v, B_p, H₀` |
| Sec. 3.2–3.4 (Fig. 3, Eqs. (7)–(15)) | Ribbon operators $F_\xi^{h,g}$, algebra relations, endpoint excitations, closed-ribbon projectors | `given a : unknown coefficients of Ribbon(G)` and `solve for a such that a a = a, a Ω = Ω, S[a] = a, T[a] = a modulo G ...` (see Convention Note 1 on index swap) |
| Sec. 4 (Fig. 4, Eq. (16)) | Untwisted boundary $(K, 1)$ on $\partial\Lambda$: $A_v^K = \frac{1}{\lvert K \rvert}\sum_{k\in K} A_v^k$, $T_l^K = B_s^K = \sum_{k\in K} T_{+,l}^k$, $H_{G,K} = H_0 + H_b$, pairwise commutativity | `given K : subgroup of G`, `given ∂Λ : boundary of Λ at y = 0`, `define L₊^K, L₋^K, A_v^K, T_l^K, Hb, H`, `claim g ↦ A_v^g, L₊^g, L₋^g : representation of G`, `unitary`, `projector`, `hermitian`, `all terms of H commute` |
| Sec. 4.1 (Eqs. (17)–(20), Prop. 4.1) | Boundary-commuting algebra $\mathcal{C}_\xi$, condensation module $\mathcal{A}(K)$, character $\chi_{\mathcal{A}(K)}$, condensation multiplicities $n_a(K)$ | `claim ∂Λ condenses 𝒜(K) : Lagrangian algebra of 𝒞`, verified across all subgroups via `check all claims for G = ..., K ∈ subgroups(...)` |
| Sec. 5 (Figs. 5–7, Eqs. (21)–(31), Lemma 5.1, Props. 5.1–5.2, Thm. 5.1, Remark 5.4) | 2-cocycle $\varphi \in H^2(K, \mathbb{C}^\times)$, twisted boundary $\widetilde{H}_{G,K}$, twisted $\mathcal{A}(K,\varphi)$ exhausting all Lagrangian algebras of $\mathcal{Z}(G)$ | Captured by `solve for a such that a a = a, a Ω = Ω, S[a] = a, T[a] = a modulo G for G ∈ {ℤ₂, ℤ₃, ℤ₄, ℤ₂xℤ₂, S₃}`, which discovers `A_H^μ` (`[μ] = [1]`) on $\mathbb{Z}_2 \times \mathbb{Z}_2$ |
| Sec. 6 (Thm. 6.1, Thm. 6.2) & App. A | Domain wall $(U, \varphi) \subseteq G \times G'$, $(C,F)$ auto-equivalence of $\mathcal{Z}(\mathbf{F}_q^+ \rtimes \mathbf{F}_q^\times)$ ($q=2 \Rightarrow \mathbb{Z}_2$, $q=3 \Rightarrow S_3$) | Reflected in $(C,F)$ symmetry of the $S_3$ condensation multiplicities and cylinder GSD matrix (see Worked Data below); domain walls $U \subseteq G \times G'$ are beyond current `gauge_model` syntax |
| Sec. 7 | Open question on non-planar surfaces with boundary | `claim dim ground space on a cylinder with boundaries K, K′ = Σ_a n_a(K) n_a(K′)` (see Scope Note 2) |
| App. B (Thm. B.1, App. B.3) | Near-field converse $\mathbf{H}^+ \rtimes \mathbf{H}^\times$; $A_6$ centralizer $Z(a) \simeq D_4$ | Motivated additional non-abelian bulk check `check all claims for G = D₄, K ∈ subgroups(D₄)` |

---

## Worked Data from `paper.pdf` and Verified `weylc` Output

### 1. $S_3$ 8-Anyon Spectrum (Sec. 2.5) and 4-Subgroup Condensation / Cylinder GSD

Let $S_3 = \langle \sigma, \tau : \sigma^2 = \tau^3 = e,\, \sigma\tau = \tau^{-1}\sigma \rangle$. $D(S_3)$ has 8 irreducible representations (Sec. 2.5 table, p. 5) with total quantum dimension $\sqrt{\sum_a d_a^2} = |S_3| = 6$:

| Label | Conjugacy Class | Centralizer $Z(a)$ | Centralizer Irrep | Quantum Dim $d_a$ | Twist $T_a$ (Eq. (43)) |
|---|---|---|---|---|---|
| $A$ | $\{e\}$ | $S_3$ | $\mathbf{1}$ (trivial) | $1$ | $1$ |
| $B$ | $\{e\}$ | $S_3$ | $\mathrm{sign}$ | $1$ | $1$ |
| $C$ | $\{e\}$ | $S_3$ | $\pi$ (2D irrep) | $2$ | $1$ |
| $D$ | $\overline{\sigma}$ ($|\overline{\sigma}|=3$) | $\mathbb{Z}_2 = \{e,\sigma\}$ | $\mathbf{1}$ | $3$ | $1$ |
| $E$ | $\overline{\sigma}$ ($|\overline{\sigma}|=3$) | $\mathbb{Z}_2 = \{e,\sigma\}$ | $[-1]$ | $3$ | $-1$ |
| $F$ | $\overline{\tau}$ ($|\overline{\tau}|=2$) | $\mathbb{Z}_3 = \{e,\tau,\tau^{-1}\}$ | $\mathbf{1}$ | $2$ | $1$ |
| $G$ | $\overline{\tau}$ ($|\overline{\tau}|=2$) | $\mathbb{Z}_3 = \{e,\tau,\tau^{-1}\}$ | $[\omega]$ | $2$ | $\omega = e^{2\pi i/3}$ |
| $H$ | $\overline{\tau}$ ($|\overline{\tau}|=2$) | $\mathbb{Z}_3 = \{e,\tau,\tau^{-1}\}$ | $[\omega^*]$ | $2$ | $\omega^* = e^{-2\pi i/3}$ |

Since $H^2(K, \mathbb{C}^\times) = 0$ for every subgroup $K \subseteq S_3$, the 6 subgroups fall into 4 conjugacy classes yielding 4 Lagrangian algebras $\mathcal{A}(K) = \bigoplus_a n_a(K)\, a$ (each satisfying $\sum_a n_a(K) d_a = |S_3| = 6$ and verified by `weylc` both via `check all claims for G = S₃` and `Ribbon(S₃)` `solve`):

| Subgroup Class $K \subseteq S_3$ | # Conj. Subgroups | Condensation Vector $[n_A, n_B, n_C, n_D, n_E, n_F, n_G, n_H]$ | Condensed Object $\mathcal{A}(K)$ | Physical Interpretation |
|---|---|---|---|---|
| $\{e\}$ | 1 | `[1, 1, 2, 0, 0, 0, 0, 0]` | $A \oplus B \oplus 2C$ | Pure chargeon condensate (Eq. (20)ff) |
| $\mathbb{Z}_2 = \{e,\sigma\}$ | 3 | `[1, 0, 1, 1, 0, 0, 0, 0]` | $A \oplus C \oplus D$ | Mixed partial charge/flux condensate |
| $\mathbb{Z}_3 = \{e,\tau,\tau^{-1}\}$ | 1 | `[1, 1, 0, 0, 0, 2, 0, 0]` | $A \oplus B \oplus 2F$ | Dual to $\{e\}$ under $(C \leftrightarrow F)$ |
| $S_3$ | 1 | `[1, 0, 0, 1, 0, 1, 0, 0]` | $A \oplus D \oplus F$ | Pure fluxion condensate (Eq. (20)) |

Cylinder ground-state degeneracy matrix $\mathrm{GSD}_{\mathrm{cyl}}(K, K') = \sum_a n_a(K)\, n_a(K')$ (verified identically by operator trace, flat-connection gauge orbits, and character inner product):

| $K \backslash K'$ | $\{e\}$ | $\mathbb{Z}_2$ | $\mathbb{Z}_3$ | $S_3$ |
|---|---|---|---|---|
| **$\{e\}$** | $6$ | $3$ | $2$ | $1$ |
| **$\mathbb{Z}_2$** | $3$ | $3$ | $1$ | $2$ |
| **$\mathbb{Z}_3$** | $2$ | $1$ | $6$ | $3$ |
| **$S_3$** | $1$ | $2$ | $3$ | $3$ |

Observe how the BSW Theorem 6.1 auto-equivalence $(C \leftrightarrow F)$ exchanges the $\{e\} \leftrightarrow \mathbb{Z}_3$ and $\mathbb{Z}_2 \leftrightarrow S_3$ rows/columns symmetrically in both the condensation table and the cylinder GSD matrix.

### 2. $\mathbb{Z}_2 \times \mathbb{Z}_2$ Nontrivial 2-Cocycle Boundary (Sec. 5)

For $G = \mathbb{Z}_2 \times \mathbb{Z}_2$, there are 5 subgroups (`{0}`, three $\mathbb{Z}_2$ subgroups, and `ℤ₂xℤ₂` itself). While $H^2(K, \mathbb{C}^\times)$ is trivial for proper subgroups, $H^2(\mathbb{Z}_2 \times \mathbb{Z}_2, \mathbb{C}^\times) \simeq \mathbb{Z}_2$, giving one nontrivial 2-cocycle class $[\mu] = [1]$ on $H = \mathbb{Z}_2 \times \mathbb{Z}_2$. The `Ribbon(G)` polynomial solver (`solve for a such that a a = a, a Ω = Ω, S[a] = a, T[a] = a modulo G`) finds all **6** Lagrangian boundaries of $D(\mathbb{Z}_2 \times \mathbb{Z}_2)$: the 5 untwisted subgroup boundaries `A_H` plus the Sec. 5 twisted boundary `A_H^μ for H = [0, 1, 2, 3], [μ] = [1]`.

### 3. $D_4$ Summary (10 Subgroups, 22 Anyons, 11 Lagrangian Algebras)

In BSW (2011), $D_4$ (order 8) appears in Appendix B.3 as the centralizer $Z(a) \simeq D_4$ of $a = (1,2)(3,4) \in A_6$. As a bulk gauge group checked in `boundary_condensation.weyl`, $D_4$ has:
- **5 conjugacy classes** of sizes $(1, 2, 1, 2, 2)$ and centralizer sizes $(8, 4, 8, 4, 4)$, yielding **$5 + 4 + 5 + 4 + 4 = 22$ anyons** in $D(D_4)$ ($8$ of dimension $1$ and $14$ of dimension $2$, $\sum d_a^2 = 8 \cdot 1^2 + 14 \cdot 2^2 = 64 = |D_4|^2$).
- **10 subgroups** in **8 conjugacy classes** ($\{e\}$, central $\mathbb{Z}_2$, two pairs of conjugate reflection $\mathbb{Z}_2$'s, $\mathbb{Z}_4$, two normal $\mathbb{Z}_2 \times \mathbb{Z}_2$'s, and $D_4$), producing 8 untwisted boundaries checked across all $10 \times 10 = 100$ cylinder pairs by `check all claims for G = D₄, K ∈ subgroups(D₄)` (plus 3 cocycle-twisted boundaries from $H^2(\mathbb{Z}_2\times\mathbb{Z}_2, U(1)) \simeq \mathbb{Z}_2$ and $H^2(D_4, U(1)) \simeq \mathbb{Z}_2$, for 11 Lagrangian algebras total).

---

## Scope & Convention Notes

1. **Ribbon Index Order Convention:** Beigi–Shor–Whalen (Eq. (7), p. 7) write $F_\xi^{h,g}$ with the *second* index $g$ delta-matched ($F_\xi^{h,g} F_\xi^{h',g'} = \delta_{g,g'} F_\xi^{hh',g}$), whereas `weyl-topo`'s `Ribbon(G)` basis writes `F[g, h]` with the *first* index $g$ delta-matched (`F[g,h] · F[g',h'] = δ_{g,g'} F[g, hh']`). Under $F_\xi^{h,g} \leftrightarrow F[g, h]$, the two ribbon algebras are isomorphic.
2. **Cylinder Ground-State Degeneracy Extension:** BSW (2011) works on a half-plane and explicitly leaves non-planar surfaces with boundary as open future work (Sec. 7, p. 23). The claim `dim ground space on a cylinder with boundaries K, K′ = Σ_a n_a(K) n_a(K′)` is `weylc`'s topological consistency check of the condensation overlap $\langle \chi_{\mathcal{A}(K)}, \chi_{\mathcal{A}(K')} \rangle$ on a finite cylinder.
3. **Untwisted Lattice Hamiltonian vs. Twisted `Ribbon(G)` Classification:** `weylc`'s lattice `gauge_model` verifies untwisted Sec. 4 subgroup boundaries $(K, 1)$ on $\partial\Lambda$, whereas `Ribbon(G)` `solve` captures both untwisted Sec. 4 boundaries and Sec. 5 cocycle-twisted boundaries $(K, \varphi)$ (including `A_H^μ` on $\mathbb{Z}_2 \times \mathbb{Z}_2$). Domain walls $U \subseteq G \times G'$ (Sec. 6) and near-field proofs (App. B) are outside current `gauge_model` / `solve` syntax and are documented here rather than encoded as `.weyl` terms.
4. **Verification Without Lean 4 (`lake`):** Because Lean 4 (`lake`) is not installed on this host, `boundary_condensation.weyl` includes no `theorem` blocks. Universal operator identities (`L₊^K`, `L₋^K`, `A_v`, `B_p`, `A_v^K`, `T_l^K` as projectors) are verified by `weylc`'s Rust normal-form typing rules (`Basis::Rule`), supplemented by exhaustive exact finite-group verification (`check`) across all subgroups of $\mathbb{Z}_2, \mathbb{Z}_2 \times \mathbb{Z}_2, S_3, D_4$ and exact cyclotomic polynomial solving (`solve`) over $\mathbb{Q}(\zeta_n)$ for $\mathbb{Z}_2, \mathbb{Z}_3, \mathbb{Z}_4, \mathbb{Z}_2 \times \mathbb{Z}_2, S_3$.

---

## Verification

All checks were run with the active debug compiler binary `/home/yizhou/weyl-lang/weyl/target/debug/weylc`:

```bash
WEYLC=/home/yizhou/weyl-lang/weyl/target/debug/weylc
FILE=/home/yizhou/weyl-lang/papers/beigi-shor-whalen-2011-quantum-double-boundary/boundary_condensation.weyl

$WEYLC fmt --check "$FILE"
$WEYLC check "$FILE"
$WEYLC run "$FILE"
```

Observed output (all exit code `0`; `check` and `run` each complete in ~49 s due to exact checks over all 10 subgroups and 100 cylinder pairs of $D_4$):

```text
ok: `/home/yizhou/weyl-lang/papers/beigi-shor-whalen-2011-quantum-double-boundary/boundary_condensation.weyl` is canonically formatted
ok: `/home/yizhou/weyl-lang/papers/beigi-shor-whalen-2011-quantum-double-boundary/boundary_condensation.weyl` passed all static checks
```

Excerpts from `$WEYLC run "$FILE"` (exit code `0`, all 23 claims and all 5 `solve` groups complete):

```text
claim 1: g ↦ A_v^g : representation of G
  computed exactly on: ℤ₂; ℤ₂xℤ₂; S₃; D₄
...
claim 9: L₊^K : projector
  for every G: the average of the representation `L₊^g` over `K` is a projector (given claim 2, claim 4)
  computed exactly on: ℤ₂ (all 2 choices of the subgroup); ℤ₂xℤ₂ (all 5 choices of the subgroup); S₃ (all 6 choices of the subgroup); D₄ (all 10 choices of the subgroup)
claim 10: L₋^K : projector
  for every G: the average of the representation `L₋^g` over `K` is a projector (given claim 3, claim 5)
claim 11: A_v : projector
  for every G: the average of the representation `A_v^g` over `G` is a projector (given claim 1, claim 6)
claim 12: B_p : projector
  for every G: a projector onto a set of configurations, by construction
claim 13: A_v^K : projector
  for every G: the average of the representation `A_v^g` over `K` is a projector (given claim 1, claim 6)
claim 14: T_l^K : projector
  for every G: a sum of the orthogonal projectors `T₊^h` over distinct elements
...
claim 21: all terms of H commute
  computed exactly on: ℤ₂ (all 2 choices of the subgroup); ℤ₂xℤ₂ (all 5 choices of the subgroup); S₃ (all 6 choices of the subgroup); D₄ (all 10 choices of the subgroup)
claim 22: ∂Λ condenses 𝒜(K) : Lagrangian algebra of 𝒞
  computed exactly on: ℤ₂ (all 2 choices of the subgroup); ℤ₂xℤ₂ (all 5 choices of the subgroup); S₃ (all 6 choices of the subgroup); D₄ (all 10 choices of the subgroup)
claim 23: dim ground space on a cylinder with boundaries K, K′ = Σ_a n_a(K) n_a(K′)
  computed exactly on: ℤ₂ (all 2 choices of the subgroup); ℤ₂xℤ₂ (all 5 choices of the subgroup); S₃ (all 6 choices of the subgroup); D₄ (all 10 choices of the subgroup)
solve for a on G = ℤ₂: 4 unknowns, 1 after linear elimination
  2 solution(s) in 2 orbit(s) modulo G; the list is complete
solve for a on G = ℤ₃: 9 unknowns, 1 after linear elimination
  2 solution(s) in 2 orbit(s) modulo G; the list is complete
solve for a on G = ℤ₄: 16 unknowns, 2 after linear elimination
  3 solution(s) in 3 orbit(s) modulo G; the list is complete
solve for a on G = ℤ₂xℤ₂: 16 unknowns, 4 after linear elimination
  6 solution(s) in 6 orbit(s) modulo G; the list is complete
    orbit of 1: A_H^μ for H = [0, 1, 2, 3], [μ] = [1]
    orbit of 1: A_H for H = [0, 1, 2, 3]
    orbit of 1: A_H for H = [0, 3]
    orbit of 1: A_H for H = [0, 2]
    orbit of 1: A_H for H = [0, 1]
    orbit of 1: A_H for H = [0]
solve for a on G = S₃: 36 unknowns, 5 after linear elimination
  6 solution(s) in 4 orbit(s) modulo G; the list is complete
    orbit of 1: A_H for H = [0, 1, 2, 3, 4, 5]
    orbit of 1: A_H for H = [0, 3, 4]
    orbit of 3: A_H for H = [0, 1]
    orbit of 1: A_H for H = [0]
```
