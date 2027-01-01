+++
id = "definition-determinant-weight"
kind = "definition"
title = "Determinant weight"
order = 1113
lean = ["AlgebraicGeometry.WeilGroup.HasDetWeight", "Representation.detWeight", "AlgebraicGeometry.WeilGroup.detWeight", "AlgebraicGeometry.WeilGroup.mem_detWeightMultiset_iff", "AlgebraicGeometry.WeilGroup.detWeightMultiset"]
+++
Let $\mathcal V$ be a nonzero [lisse](@definition-lisse-sheaves) [Weil sheaf](@definition-weil-structure) of rank $r$ on a [smooth](stacks:01V5)
[geometrically connected](stacks:0362) curve $U_0$, let $\rho$ be the corresponding
representation of $W(U_0)$, and let $s\in W(U_0)$ be a lift of degree
one. The *determinant weight* of $\mathcal V$ is

$$
\operatorname{dw}_\iota(\mathcal V)
=\frac{\lambda_\iota(\det\rho(s))}{r}
$$

(this does not depend on $s$, Corollary [corollary-determinant-weights]).
For a [lisse](@definition-lisse-sheaves) [Weil sheaf](@definition-weil-structure) $\mathcal V$ we write $\operatorname{DW}(\mathcal V)$
for the set of determinant weights of its irreducible constituents.
