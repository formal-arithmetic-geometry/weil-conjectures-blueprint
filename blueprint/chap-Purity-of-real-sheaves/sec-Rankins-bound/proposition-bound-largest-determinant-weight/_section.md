+++
id = "proposition-bound-largest-determinant-weight"
kind = "proposition"
title = "A bound by the largest determinant weight"
order = 1165
lean = ["AlgebraicGeometry.WeilGroup.sq_norm_le_rpow_of_isReal"]
uses = ["definition-determinant-weight", "definition-weil-representation", "definition-real-sheaves"]
+++
Let $U_0/\mathbf F_q$ be a [smooth](stacks:01V5) [geometrically connected](stacks:0362) [affine](stacks:01HW) curve
and let $\mathcal G\ne0$ be a [lisse](@definition-lisse-sheaves) $\iota$-[real](@definition-real-sheaves) [Weil sheaf](@definition-weil-structure).  If $\beta$
is the largest [determinant weight](@definition-determinant-weight) of its irreducible Weil constituents,
then

$$
|\iota(\alpha)|^2\le q_x^\beta
\quad(x\in|U_0|,\ \alpha\text{ an eigenvalue on }\mathcal G_{\bar x}).
$$
