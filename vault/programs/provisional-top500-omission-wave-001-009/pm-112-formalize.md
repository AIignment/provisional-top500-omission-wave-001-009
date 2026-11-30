---
id: "pm-112-formalize"
type: step
program: "provisional-top500-omission-wave-001-009"
title: "Formalize Cohen-Lenstra class-group distributions for quadratic number fields in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/provisional-top500-omission-wave-001-009/#step-pm-112-formalize"
tags:
  - agihome/step
  - agihome/program/provisional-top500-omission-wave-001-009
  - agihome/status/verified
---

# Formalize Cohen-Lenstra class-group distributions for quadratic number fields in Lean 4

Program: [[programs/provisional-top500-omission-wave-001-009/index|Cohen-Lenstra class-group distributions for quadratic number fields]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Cohen-Lenstra class-group distributions for quadratic number fields: For u in {0,1} let K_u(X) be the set of isomorphism classes of quadratic number fields K with |disc(K)| < X that are imaginary (u = 0) or real (u = 1). For each fixed odd prime p and each finite abelian p-group A, prove that the limit as X tends to infinity of #{K in K_u(X) : Cl(K)[p^infinity] is isomorphic to A} / #K_u(X) exists and equals (1/Z_u(p)) * |A|^{-u} / |Aut(A)|, where Z_u(p) is the sum over isomorphism classes of finite abelian p-groups B of |B|^{-u}/|Aut(B)| (so Z_0(p) = prod_{i>=1}(1-p^{-i})^{-1} and Z_1(p) = prod_{i>=2}(1-p^{-i})^{-1}). Cl(K) is the ordinary ideal class group and Cl(K)[p^infinity] its Sylow p-subgroup. No assertion is made for p = 2, for narrow class groups, for a joint law over several primes, or for any non-quadratic family.

## Dependencies

### Unlocks

- [[programs/provisional-top500-omission-wave-001-009/pm-112-frontier|Map barriers, subcases & attack frontier for Cohen-Lenstra class-group distributions for quadratic number fields]]

<!-- agihome:end -->

## Notes
