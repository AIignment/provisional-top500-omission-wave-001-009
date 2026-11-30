---
id: "prog:provisional-top500-omission-wave-001-009"
type: program
slug: "provisional-top500-omission-wave-001-009"
title: "Cohen-Lenstra class-group distributions for quadratic number fields"
category: "Number theory & arithmetic geometry"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/provisional-top500-omission-wave-001-009/"
repo: "https://github.com/AIignment/provisional-top500-omission-wave-001-009"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Cohen-Lenstra class-group distributions for quadratic number fields

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/provisional-top500-omission-wave-001-009/)

For u in {0,1} let K_u(X) be the set of isomorphism classes of quadratic number fields K with |disc(K)| < X that are imaginary (u = 0) or real (u = 1). For each fixed odd prime p and each finite abelian p-group A, prove that the limit as X tends to infinity of #{K in K_u(X) : Cl(K)[p^infinity] is isomorphic to A} / #K_u(X) exists and equals (1/Z_u(p)) * |A|^{-u} / |Aut(A)|, where Z_u(p) is the sum over isomorphism classes of finite abelian p-groups B of |B|^{-u}/|Aut(B)| (so Z_0(p) = prod_{i>=1}(1-p^{-i})^{-1} and Z_1(p) = prod_{i>=2}(1-p^{-i})^{-1}). Cl(K) is the ordinary ideal class group and Cl(K)[p^infinity] its Sylow p-subgroup. No assertion is made for p = 2, for narrow class groups, for a joint law over several primes, or for any non-quadratic family.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/provisional-top500-omission-wave-001-009/pm-112-formalize|Formalize Cohen-Lenstra class-group distributions for quadratic number fields in Lean 4]] `verified` · w20
- [[programs/provisional-top500-omission-wave-001-009/pm-112-frontier|Map barriers, subcases & attack frontier for Cohen-Lenstra class-group distributions for quadratic number fields]] `verified` · w30

<!-- agihome:end -->

## Notes
