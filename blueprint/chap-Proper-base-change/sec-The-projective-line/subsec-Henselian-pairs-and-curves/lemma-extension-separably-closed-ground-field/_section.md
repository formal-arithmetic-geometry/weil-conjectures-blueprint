+++
id = "lemma-extension-separably-closed-ground-field"
kind = "lemma"
title = "Separably closed field extension"
order = 364
lean = ["AlgebraicGeometry.IsCurve.bijective_cohomologyMap_of_isSepClosed"]
uses = ["definition-torsion-sheaves"]
+++
Let $k\subseteq k'$ be separably closed fields, let $C$ be [proper](stacks:01W1) over $k$
with $\dim C\leq1$, and let $F$ be a [classical](@definition-classical-pro-etale-sheaves) [torsion](@definition-torsion-sheaves) abelian sheaf
on [$C_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site). Then the natural map

$$
H^q(C,F)\xrightarrow{\sim}H^q(C_{k'},F|)
\qquad(q\geq0)
$$

is an isomorphism.
