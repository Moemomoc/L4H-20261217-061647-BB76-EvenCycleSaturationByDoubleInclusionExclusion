# Minimum saturation for even cycles in a cube

## Original statement

For integers $\ell\ge2$ and $2\ell\le2^d$, prove that $\operatorname{sat}(Q_d,C_{2\ell})=R$. Exhibit attainment and prove the lower bound.

## Source or original work

Morrison, Noel and Scott ask for the minimum. The double inclusion-exclusion formula is proposed here.

## Definitions and assumptions

For a finite simple graph with edge set $E$, a spanning edge set $F$ is saturated for a family $\mathcal C$ of forbidden edge sets if it contains none of them but adding any one missing host edge creates one. Write $\operatorname{sat}$ for the fewest edges in such an $F$. The cube $Q_d$ has binary words of length $d$ as vertices and edges between words differing in exactly one coordinate. Take all simple cycles of the specified length in this cube as $\mathcal C$. Write $N=|E|$, $b=2^N+1$ and $\mathcal D_U=\{C\setminus U:C\in\mathcal C,\ |C\cap U|\le1\}$. Define $Z=\sum_{U\subseteq E}(-b)^{|U|}\sum_{A\subseteq\mathcal D_U}(-1)^{|A|}(1+b)^{|(E\setminus U)\setminus\bigcup A|}$ and $R=N-\lfloor\log_b |Z|\rfloor$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Saturation in the Hypercube

https://web.archive.org/web/20260615233059id_/https://openproblemgarden.org/op/saturation_in_the_hypercube

File SHA-256: aedef6b6262ed8bf21410e315ec896aab5bf647105d0ead0f8c8cd32c9a0b50d

Open Problem Garden, node 60002, Question, even cycles

What is the saturation number of cycles of length $ 2\ell $ in the $ d $-dimensional hypercube?
