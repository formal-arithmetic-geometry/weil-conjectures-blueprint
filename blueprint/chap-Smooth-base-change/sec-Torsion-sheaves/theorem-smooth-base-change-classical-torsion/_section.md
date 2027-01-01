+++
id = "theorem-smooth-base-change-classical-torsion"
kind = "theorem"
title = "Smooth base change for classical torsion sheaves"
order = 663
lean = ["AlgebraicGeometry.Etale.isIso_baseChangeHomologyMap_of_smooth"]
uses = ["definition-derived-base-change-map"]
+++
In (8.1), suppose $g$ is [smooth](stacks:01V5) and $f$ is
[quasi-compact](stacks:01K3) and [quasi-separated](stacks:01KK). Let $F$ be a [classical](@definition-classical-pro-etale-sheaves) [torsion
abelian sheaf](@definition-torsion-sheaves) on [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site) which is the filtered union of its
subsheaves [$F[n]$](@definition-torsion-sheaves) for the positive integers $n$ invertible on $Y$.
Then for every $q\geq0$ the degree-$q$ [base change map](@definition-pro-etale-base-change-map) induced by
(4.5)

$$
g^*R^qf_*F\longrightarrow R^qf'_*g'^*F
$$

is an isomorphism.
