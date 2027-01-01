+++
id = "corollary-degree-jacobian"
kind = "corollary"
title = "Degree and the Jacobian"
order = 1555
lean = ["AlgebraicGeometry.Scheme.exists_jacobian_addEquiv_prod", "AlgebraicGeometry.Scheme.coe_ker_picDegreeHom", "AlgebraicGeometry.Scheme.exists_mulEquiv_prod_ker_picDegreeHom", "AlgebraicGeometry.Scheme.picDegreeHom_ofClosedPoint", "AlgebraicGeometry.Scheme.surjective_picDegreeHom"]
uses = ["definition-abelian-variety", "definition-relative-picard-functor", "theorem-picard-scheme-jacobian-over-separably"]
+++
Let $C$ be a [smooth](stacks:01V5) [proper](stacks:01W1) [connected](stacks:004S) curve over an [algebraically closed](stacks:09GQ)
field $k$. There is an exact sequence

$$
0\longrightarrow J(C)(k)
\longrightarrow\operatorname{Pic}(C)
\xrightarrow{\deg}\mathbf Z\longrightarrow0,
$$

and a point $P\in C(k)$ splits it by $d\mapsto\mathcal O_C(dP)$.
