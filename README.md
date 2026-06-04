# Geometric Unity — Gate 1: Shiab Operator Uniqueness

**Status:** CLOSED — PASS  
**Date:** June 4, 2026  
**Charter:** Research Assistant Charter v2.0  

## What This Is

Eric Weinstein's Geometric Unity (GU) proposes a unified field theory 
based on a 14-dimensional "Observerse" Y^{7,7} = Met(X^{1,3}). The 
central dynamical object is a "Shiab operator" — a load-bearing 
projection operator in the GU Lagrangian whose derivation Weinstein 
states he cannot reconstruct.

This repository documents the first complete derivation of the Shiab 
operator from first principles, produced by a distributed AI research 
team operating under the Research Assistant Charter v2.0.

## The Result

The Shiab operator is **unique up to an overall real scalar multiple**.  
The coefficient in the two-term expression is **−1/2**, exactly 
analogous to the Einstein tensor G_{μν} = R_{μν} − (1/2)g_{μν}R.

The unique operator is:

```
⊙_ε ξ = [(ε⁻¹Φ₁ε) ∧ (∗ξ)]
       − (∗/2)[(ε⁻¹Φ₁ε) ∧ ∗[(ε⁻¹Φ₂ε) ∧ (∗ξ)]]
```

where Φ₁ = γ^μ (degree-1 Clifford generator) and 
Φ₂ = γ^{μν} (degree-2 Clifford generator).

## The Proof Chain

| Step | Constraint | Effect | Mechanism |
|------|------------|--------|-----------|
| 1 | Gauge covariance | Built in | ε-conjugation of Clifford generators |
| 2 | Weyl annihilation | 4 → 2 parameters | Einstein tensor uniqueness |
| 3 | Bianchi perpendicularity | 2 → 1 parameter | Contracted Bianchi identity |
| **Result** | | **Unique up to scalar** | **Ratio β/α = −1/2** |

## What This Is Not

This does not prove GU is a correct physical theory. It establishes 
that one previously unresolved mathematical component — the Shiab 
operator — is well-defined and uniquely determined. Gates 2-4 remain 
open.

## Research Team

| Role | System |
|------|--------|
| Lead synthesizer | Claude (Anthropic Sonnet 4.6) |
| Primary computation | DeepSeek (Expert mode) |
| Adversarial review | Kimi |
| Analogical exploration | Gemini |
| Literature search | Sage/ChatGPT |
| Intelligence gathering | Grok |
| Human principal | Justin |

## Repository Structure

```
GATE1_SHIAB_UNIQUENESS.md   — The complete technical document
CHARTER.md                  — Research Assistant Charter v2.0
STATUS.md                   — Current gate status
prompts/                    — All AI prompts used
responses/                  — All AI responses received
docs/                       — Supporting documents
```

## Citation

```
Justin et al. (distributed AI collaboration),
"Gate 1: Shiab Operator Uniqueness — A Derivation of the
Load-Bearing Operator in Eric Weinstein's Geometric Unity,"
June 4, 2026. Research Assistant Charter v2.0.
https://github.com/justindbilyeu/geometric-unity-gate1
```

## License

MIT License. See LICENSE file.

## Constitutional Principle

*No Claims Without Tests. No Tests Without Thresholds.  
No Thresholds Without Numbers. No Numbers Without a Run.*
