# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    A one-third exponent for exact Subset Sum

## Original statement

    For $n$ signed binary integers $a_1,\ldots,a_n$ and a signed binary target $b$, is there a deterministic algorithm deciding whether $\sum_{i\in I}a_i=b$ for some index set $I$ in worst-case time $O(2^{n/3}\operatorname{poly}(L))$?

## Source or original work

    Richard J. Lipton asked for the one-third exponent. His May 2010 reply distinguishes random inputs from the worst case. We use bit complexity with polynomial overhead in the input length. The comments cite a heuristic for random instances and a polynomial-space algorithm with pseudopolynomial running time. Neither gives the requested worst-case bound.

## Definitions and assumptions

    Let $L$ be the total encoding length, including signs and delimiters. Use a deterministic multitape machine, with a worst-case bound on every valid input. On polynomial bit-length inputs the overhead is polynomial in $n$.
