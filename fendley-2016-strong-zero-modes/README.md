# Fendley (2016): Strong Zero Modes in the XYZ / Interacting Majorana Chain

## Citation

- **Author:** Paul Fendley
- **Title:** *Strong zero modes and eigenstate phase transitions in the XYZ/interacting Majorana chain*
- **Journal:** *J. Phys. A: Math. Theor.* **49** (2016) 30LT01 (`doi:10.1088/1751-8113/49/30/30LT01`)
- **Preprint:** `arXiv:1512.03441` ([abstract](https://arxiv.org/abs/1512.03441), [PDF](https://arxiv.org/pdf/1512.03441), local copy: [`paper.pdf`](./paper.pdf))

---

## Model Overview & Jordan–Wigner Mapping

Fendley (2016) considers the open-boundary spin-$\frac{1}{2}$ XYZ chain on $L$ sites (Eq. (1)):

$$H = \sum_{j=1}^{L-1} \left( J_x \sigma^x_j \sigma^x_{j+1} + J_y \sigma^y_j \sigma^y_{j+1} + J_z \sigma^z_j \sigma^z_{j+1} \right) = V + T,$$

with global $\mathbb{Z}_2 \times \mathbb{Z}_2$ spin-flip symmetries $D_\alpha = \prod_{j=1}^L \sigma^\alpha_j$ ($\alpha \in \{x,y,z\}$). In the $z$-ordered phase $|X| < 1, |Y| < 1$ (where $X = J_x / J_z$ and $Y = J_y / J_z$), the paper constructs an explicit Hermitian strong zero mode (SZM) $\Psi$ (Eq. (2)) that anticommutes with $D_x$ (and $D_y$), squares to a pure scalar $\Psi^2 = (1 - X^2)^{-1}(1 - Y^2)^{-1} I$ (Eq. (3)), and commutes with $H$ up to exponentially suppressed finite-size boundary terms (and **exactly** when the far boundary site $L+1$ is coupled only via $J_z \sigma^z_L \sigma^z_{L+1}$).

In [`strong_zero_modes.weyl`](./strong_zero_modes.weyl), we work on a $5$-site open chain under **Jordan–Wigner Convention A** ($\sigma^x$-string), matching Weyl's Majorana normalization $a_j^2 = b_j^2 = 1$:

$$a_j = \left(\prod_{k=1}^{j-1} \sigma^x_k\right) \sigma^z_j, \qquad b_j = -\left(\prod_{k=1}^{j-1} \sigma^x_k\right) \sigma^y_j \qquad (j = 1,\dots,5).$$

Under this mapping:
- Local parity is $-i a_j b_j = \sigma^x_j = 1 - 2 c_j^\dagger c_j$, so global fermion parity coincides with Fendley's $\mathbb{Z}_2$ symmetry $P = D_x = \prod_{j=1}^5 (1 - 2 c_j^\dagger c_j)$.
- The $J_z$ and $J_y$ couplings become quadratic Majorana hoppings, while $J_x$ becomes a **quartic** four-fermion interaction coupling the two Majorana chains:
  $$V = -i J_z \sum_{j=1}^{4} b_j a_{j+1}, \qquad T = \sum_{j=1}^{4} \left( i J_y a_j b_{j+1} - J_x a_j b_j a_{j+1} b_{j+1} \right).$$
- A fermion-parity-odd SZM ($\{P, \Psi\} = 0$) maps directly to an odd-degree Hermitian polynomial in the Majorana operators starting at $\Psi^{(0)} = \sigma^z_1 = a_1$.

### Key Physical Assumptions

1. **Regime of convergence (infinite-chain SZM):** $|J_x| < |J_z|$ and $|J_y| < |J_z|$ ($X^2 < 1, Y^2 < 1$). All polynomial identities verified in `strong_zero_modes.weyl` hold algebraically for arbitrary real $(J_x, J_y, J_z)$ once denominators $J_z^k$ are cleared.
2. **Open boundary conditions:** $H = V + T$ has free boundaries on sites $1 \dots 5$; for the exact finite-chain symmetry check, $\widetilde{H} = H_{\text{fixed}} = V + T_{1..3}$ retains $-i J_z b_4 a_5$ while omitting $T_4$ at the far boundary (Fendley, *"$\Psi$ as a symmetry operator"*).

---

## Mapping Between Paper and `strong_zero_modes.weyl`

| Paper Section / Equation | Physical Statement in Fendley (2016) | Weyl Declarations & `claim` Statements |
|---|---|---|
| *"The XYZ chain"*, Eq. (1) | Majorana CAR & JW mapping; $H = V + T$ Hermiticity and $[H, D_x] = 0$ with $D_x^2 = I$ | `a₁..a₅`, `b₁..b₅`, `P`, `V`, `T`, `H`; `claim a₁ a₁ = 1`, `[a₁, b₁]₊ = 0`, `−i a₁ b₁ = 1 − 2 c†_1 c_1`, `P : Hermitian`, `P P = 1`, `V : Hermitian`, `T : Hermitian`, `H : Hermitian`, `[H, P] = 0` |
| *"Strong zero mode for $J_x = 0$"*, Eq. (4) | Free-fermion SZM $\Psi|_{J_x=0} = \sum_s (-Y)^s a_{2s+1}$ commutes with $H_{\text{free}}$ on odd $L=5$ and squares to $(1+Y^2+Y^4)I$ | `H_free`, `Psi_free = Jz² a₁ − Jz Jy a₃ + Jy² a₅`; `claim Psi_free† = Psi_free`, `[P, Psi_free]₊ = 0`, `[H_free, Psi_free] = 0`, `Psi_free Psi_free = (Jz⁴ + Jz² Jy² + Jy⁴) * 1` |
| *"Strong zero mode by iteration"*, Eqs. (5)–(8) | Order-by-order cancellation $[V, \Phi_0] = 0$, $[T, \Phi_0] + [V, \Phi_1] = 0$, $[T, \Phi_1] + [V, \widetilde{\Phi}_2] = 0$, $[V, \sigma^z_2] = 0$, and $[H, \Phi] = [T, \Phi_2]$ | `Phi0`, `Phi1`, `Phi2_tilde`, `sz2_op`, `Phi2_mod`, `Phi2`, `Phi`; `claim [V, Phi0] = 0`, `[T, Phi0] + [V, Phi1] = 0`, `[T, Phi1] + [V, Phi2_tilde] = 0`, `[V, sz2_op] = 0`, `[T, Phi1] + [V, Phi2] = 0`, `[H, Phi] = [T, Phi2]`, `Phi† = Phi`, `[P, Phi]₊ = 0` |
| *"Strong zero mode by iteration"* & Eq. (3) | Adding $+XY\sigma^z_2$ (`Phi2_mod`) cancels the $O(J_z^2 J_x J_y)$ off-diagonal term $2i J_x J_y J_z^2 b_1 a_2$ in $\Phi^2$, matching $(1+X^2+Y^2)I$ | `claim Phi0 Phi0 = Jz⁴ * 1`, `[Phi0, Phi1]₊ = 0`, `claim Phi1 Phi1 + [Phi0, Phi2_tilde]₊ = Jz² (Jx² + Jy²) * 1 + 2 i Jx Jy Jz² b₁ a₂`, `claim Phi1 Phi1 + [Phi0, Phi2]₊ = Jz² (Jx² + Jy²) * 1` |
| *"$\Psi$ as a symmetry operator"*, Eq. (2) | Truncated Eq. (2) for $b \le L+1$ ($L=4$, 29 Majorana words) commutes **exactly** with $\widetilde{H} = H_{\text{1..4}} + J_z \sigma^z_4 \sigma^z_5$ | `T_13`, `H_fixed`, `Psi_L4` (`Psi_b1 + ... + Psi_b5_b`); `claim Psi_L4† = Psi_L4`, `[P, Psi_L4]₊ = 0`, `[H_fixed, Psi_L4] = 0` |

---

## Scope & Modeling Notes

1. **Finite chain length ($N = 5$):** All operators and identities are instantiated explicitly on a $5$-site open chain (`given Λ : open chain of 5 sites`) without symbolic site-sum combinators (`Σ_i`), ensuring every `claim` is decided by Weyl's exact CAR normal-form engine (`weyl-hir/src/elaborate/fermi.rs`).
2. **Complex-fermion CAR encoding:** The $10$ Majorana modes $(a_1, b_1, \dots, a_5, b_5)$ are represented via $5$ complex fermion modes `c_1..c_5` (`a_j = c_j + c†_j`, `b_j = -i(c_j - c†_j)`), keeping the parity operator $P = \prod_{j=1}^5 (1 - 2 c_j^\dagger c_j)$ at $2^5 = 32$ CAR terms instead of $4^5 = 1024$.
3. **Cleared denominators:** Because Weyl's normal-form kernel supports division only by nonzero rational constants (not symbolic couplings `/ Jz`), all SZM expressions are cleared of $J_z$ denominators: $\Phi_k = J_z^2 \Psi^{(k)}$, $\Psi_{\text{free}} = J_z^2 \Psi|_{J_x=0}$, and $\Psi_{L=4} = J_z^8 \Psi_{b \le 5}$.
4. **Free-boundary truncation vs. fixed-boundary exactness:** On the free-boundary $5$-site chain, `Psi_free` commutes exactly with `H_free` because $L=5$ is odd, while the interacting perturbative truncation `Phi` leaves the $O(\ge 3)$ commutator `[T, Phi2]`. For the exact interacting finite-size check, `H_fixed` ($L=4$ bulk + fixed $-i J_z b_4 a_5$ boundary) commutes identically with `Psi_L4`.

---

## Verification

Run using the active compiler binary `/home/yizhou/weyl-lang/weyl/target/debug/weylc`:

```bash
/home/yizhou/weyl-lang/weyl/target/debug/weylc fmt --check /home/yizhou/weyl-lang/papers/fendley-2016-strong-zero-modes/strong_zero_modes.weyl
/home/yizhou/weyl-lang/weyl/target/debug/weylc check /home/yizhou/weyl-lang/papers/fendley-2016-strong-zero-modes/strong_zero_modes.weyl
/home/yizhou/weyl-lang/weyl/target/debug/weylc run /home/yizhou/weyl-lang/papers/fendley-2016-strong-zero-modes/strong_zero_modes.weyl
```

Observed output (all exit code `0`):

- `weylc fmt --check`: `ok: .../strong_zero_modes.weyl is canonically formatted`
- `weylc check`: `ok: .../strong_zero_modes.weyl passed all static checks` (all 32 `claim` statements verified in CAR normal form; verified via 32/32 negative mutation tests that corrupting any claim triggers `E0340`/`E0301`)
- `weylc run`:
  ```text
  model: Fendley (2016): strong zero modes in the XYZ / interacting Majorana chain
  sir: 4 term template(s), 1 derive node(s)
  ```
