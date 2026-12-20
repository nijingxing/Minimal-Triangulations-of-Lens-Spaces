# lens-space-triangulations
An AI-assisted proposed proof of the Jaco–Rubinstein conjecture on minimal triangulations of lens spaces, developed with OpenAI Codex in a few weeks. Lean 4 formalization in progress. Independent verification pending.
# Minimal Triangulations of Lens Spaces

Over the course of a few weeks, with the assistance of OpenAI Codex (from 6.2 to 6.3 Astra), I have developed what appears to be a complete proof of the **The Matveev–Jaco–Rubinstein Conjecture on Minimal Triangulations of Lens Spaces**.

## The Conjecture

The [Matveev–Jaco–Rubinstein Conjecture](https://arxiv.org/abs/0805.2425) (conjecture 4) asserts that every minimal layered triangulation of a lens space is a minimal triangulation among all possible triangulations of that space. Moreover, it is the unique minimal triangulation up to combinatorial isomorphism, except for $S^3$, $\mathbb{RP}^3$, and $L(3,1)$.

In particular, for every lens space $L(p,q)$ with $p\geq 4$, $0<q<p$, and $\gcd(p,q)=1$, the conjectured minimum number of tetrahedra is

$$
c(L(p,q))=E(p,q)-3,
$$

where $E(p,q)$ denotes the sum of the partial quotients in the regular continued fraction expansion of $p/q$.

## Contents and Future Releases

This repository contains the manuscript presenting the proposed proof of the general conjecture, together with an earlier paper addressing the special case $L(p,1)$. Major mathematical proof, paper editing and computational code are done by Codex.

A complete formalization in **Lean 4** is currently under development and compilation. The formalization will be made publicly available upon completion.

Throughout the formalization process, a collection of reusable definitions, constructions, and formally verified theorems in geometric topology is also being developed. These resources will be released publicly to support further research and formalization efforts in the mathematical community.

## Verification Status

**The proposed proof has not yet been independently verified in its entirety, either by human experts or by a formal proof assistant.**

Although portions of the argument have already undergone computational checks and successful Lean verification, the correctness of the complete proof remains an open question.

I warmly welcome independent scrutiny, critical feedback, attempts to identify counterexamples or logical gaps, and contributions toward the formal verification of the argument.
