# 19 - Otto Calculus Portfolio

## Overview
Applies **Otto Calculus** — the differential geometry of optimal transport on probability distributions — to portfolio optimization. Models portfolio rebalancing as geodesic flow in the Wasserstein space of probability distributions.

## Files
| File | Description |
|------|-------------|
| `otto_calculus_portfolio.py` | Otto calculus portfolio optimizer (~27 KB) |
| `otto_calculus_comparison.png` | Comparison of methods (~332 KB) |

## Method

### Otto Calculus Framework
Otto Calculus treats the space of probability distributions as an infinite-dimensional Riemannian manifold equipped with the **Wasserstein-2 metric**. Gradient flows in this space minimize functional objectives while tracking the geometry of distribution transport.

Key concepts:
- **Wasserstein distance** `W_2(p, q)` — cost of transporting portfolio `p` to `q`
- **Continuity equation** — governs distribution evolution under drift
- **Otto metric** — local inner product on distribution space
- **Gradient flow** — portfolio dynamics follows steepest descent in Wasserstein space

### Portfolio Application
- Portfolio weights `p = (w_1, ..., w_n)` treated as probability distributions
- Rebalancing cost modeled as Wasserstein transport cost
- Free energy minimization drives portfolio to optimal allocation
- Temperature T controls the entropy regularization

## Outputs
- `otto_calculus_comparison.png`: side-by-side comparison of Otto calculus vs. Markowitz vs. entropic HRP portfolio allocations

## Dependencies
- `numpy`
- `scipy`
- `matplotlib`
- `torch`

## Usage
```bash
python otto_calculus_portfolio.py
```
