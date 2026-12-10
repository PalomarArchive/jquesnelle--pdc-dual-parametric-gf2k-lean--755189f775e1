# Parametric Beyond-Isotropy Phase-Polynomial T-Count Lower Bounds (Lean 4)

Standalone Palomar-ready Lean 4 (`module`-system) formalization.

- **Companion paper & full verification archive:** [NousResearch/math-and-science (`primal_dual_clifford_t`)](https://github.com/NousResearch/math-and-science/tree/37014c85289b06c448eabad5d7d0b00dadfdbc60/primal_dual_clifford_t)
- **Target specification:** [`Challenge.lean`](Challenge.lean)
- **Verified proof entrypoint:** [`Solution.lean`](Solution.lean)
- **Comparator config:** [`comparator.json`](comparator.json)
- **Formalization metadata:** [`formalization.yaml`](formalization.yaml)

## Verified theorems

All bounds hold strictly for symmetric 3-tensor Waring rank / phase-polynomial $T$-count (`HasSameSignature` over $\mathbb{F}_2$), matching zero-ancilla $\{\mathrm{CNOT}, T\}$ circuits modulo diagonal Cliffords (distinct from measurement-assisted or arbitrary internal-Hadamard Clifford+$T$ models):

- `PdcParametricGF.gf2k_universal_seven_k_lower_bound`: for every $k \ge 1$ and every tripartite pure-cubic division-algebra tensor on $3k$ variables (including every $\mathrm{GF}(2^k)$ multiplier), every signature-equivalent decomposition requires at least $7k$ parity columns (strictly beating the $6k + 1$ isotropy floor by $k - 1$ for all $k \ge 2$).
- `PdcParametricGF.gf2k_universal_seven_k_plus_one_ge16`: for every $k \ge 16$, every such tensor requires at least $7k + 1$ parity columns.
- `PdcParametricGF.gf2p2_beyond_iso` .. `PdcParametricGF.gf2p6_beyond_iso`: concrete beyond-isotropy lower bounds on pinned $\mathrm{GF}(2^k)$ multiplier tensors: $T \ge 16$ ($k=2$), $T \ge 21$ ($k=3$), $T \ge 30$ ($k=4$, beating the Delsarte LP bound $29$), $T \ge 36$ ($k=5$), and $T \ge 44$ ($k=6$).

All theorems use only Lean's standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## Reproducing locally

```bash
lake exe cache get
lake build
export PATH="$(lean --print-prefix)/bin:$PATH"
lake comparator --paranoid
```

## License

MIT — see [LICENSE](LICENSE).
