# A one-third exponent for exact Subset Sum

## Original statement

For $n$ signed binary integers $a_1,\ldots,a_n$ and a signed binary target $b$, is there a deterministic algorithm deciding whether $\sum_{i\in I}a_i=b$ for some index set $I$ in worst-case time $O(2^{n/3}\operatorname{poly}(L))$?

## Source or original work

Richard J. Lipton asked for the one-third exponent. His May 2010 reply distinguishes random inputs from the worst case. We use bit complexity with polynomial overhead in the input length. The comments cite a heuristic for random instances and a polynomial-space algorithm with pseudopolynomial running time. Neither gives the requested worst-case bound.

## Definitions and assumptions

Let $L$ be the total encoding length, including signs and delimiters. Use a deterministic multitape machine, with a worst-case bound on every valid input. On polynomial bit-length inputs the overhead is polynomial in $n$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Exponential Algorithms for Knapsack

https://web.archive.org/web/20241203142017id_/http://www.openproblemgarden.org/op/exponential_algorithms_for_knapsack

File SHA-256: 2b856022f0ea4b4d869891435ed5ce6d484cc6fbe7c62648be4541c35b56f957

Open Problem Garden, node 36311, one-third exponent

The famous 0-1 Knapsack problem is: Given $ a_{1},a_{2},\dots,a_{n} $ and $ b $ integers, determine whether or not there are $ 0-1 $ values $ x_{1},x_{2},\dots,x_{n} $ so that $$ \sum_{i=1}^{n} a_{i}x_{i} = b.$$ The best known worst-case algorithm runs in time $ 2^{n/2} $ times a polynomial in $ n $. Is there an algorithm that runs in time $ 2^{n/3} $?
