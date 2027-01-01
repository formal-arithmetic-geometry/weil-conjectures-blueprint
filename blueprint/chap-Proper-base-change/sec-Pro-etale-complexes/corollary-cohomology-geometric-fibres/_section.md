+++
id = "corollary-cohomology-geometric-fibres"
kind = "corollary"
title = "Cohomology of geometric fibres"
order = 406
lean = ["AlgebraicGeometry.Etale.cohomology_geometricFibres", "AlgebraicGeometry.Etale.sheafFiberRightDerivedLowerStarIsoOfIsProper"]
uses = ["definition-torsion-sheaves"]
+++
Under the hypotheses of Theorem [theorem-proper-base-change-classical-pro], for every
[geometric point](stacks:03PO) $\bar y:\operatorname{Spec}(\Omega)\to Y$ there is a
canonical isomorphism

$$
(Rf_*K)_{\bar y}\simeq
R\Gamma\bigl(X_{\bar y,\mathrm{pro}\acute{e}t},K|_{X_{\bar y}}\bigr).
$$

For a [classical](@definition-classical-pro-etale-sheaves) [torsion](@definition-torsion-sheaves) sheaf $F$ of $\Lambda$-modules this says

$$
(R^qf_*F)_{\bar y}\simeq
H^q_{\mathrm{pro}\acute{e}t}(X_{\bar y},F|_{X_{\bar y}})\qquad(q\geq0).
$$
