+++
id = "lemma-sections-geometric-fibre"
kind = "lemma"
title = "Sections over a geometric fibre"
order = 332
lean = ["AlgebraicGeometry.Etale.bijective_stalkToFibreSections_of_isProper"]
+++
Let $f:X\to Y$ be [proper](stacks:01W1), let $F$ be an étale sheaf of sets on $X$, and
let $\bar y:\operatorname{Spec}\Omega\to Y$ be a [geometric point](stacks:03PO). Then
restriction is a bijection

$$
(f_*F)_{\bar y}\xrightarrow{\sim}
\Gamma(X_{\bar y},F|_{X_{\bar y}}).
\tag{4.6}
$$
