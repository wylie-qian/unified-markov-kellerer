# Selected mathematical research

These projects use computation to find patterns and Lean to verify specific mathematical claims. Start with the result and its evidence; the project notes distinguish local checks from external acceptance.

| Project | What to read | Verification status |
|---|---|---|
| Four-dimensional determinants | [Research README](https://github.com/wylie-qian/marcus-de-oliveira-4d), [public Lean archive](https://gist.github.com/wylie-qian/2c6fbccaa5deb2740dfa3bcf0a1907e2) and [upstream reduction PR](https://github.com/lefttosolve2/open-math-agents/pull/186783) | Scoped proof checked locally. The PR is a reduction, not an accepted full proof. |
| Linear programming | [Exact certificates and bounds](https://github.com/wylie-qian/strongly-polynomial-lp) | Structured certificates, model-dependent bounds, and Lean-checked supporting lemmas. |
| Markov martingales | [Gaussian result](round-01-gaussian/README.md) and [theorem ledger](THEOREM_REGISTRY.md) | Lean checks the matrix and integral optimization, not the full stochastic-process result. |
| Adam on separable data | [Experiment and settings](https://github.com/wylie-qian/adam-implicit-bias-reproduction) | Partial reproduction with a quantitative robustness check; not a contradiction of the original theorem. |

The [Adam crossover notes](https://github.com/wylie-qian/adam-crossover-lean) are an exploratory model, not a verified proof. The [online PCA repository](https://github.com/wylie-qian/hebbian-pca) documents a separate Lean development; the proof [merged upstream](https://github.com/lefttosolve2/open-math-agents/pull/173689) under another contributor's account.
