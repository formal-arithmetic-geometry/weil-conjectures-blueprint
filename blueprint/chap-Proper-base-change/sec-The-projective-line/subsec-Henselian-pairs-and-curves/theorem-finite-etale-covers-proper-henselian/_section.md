+++
id = "theorem-finite-etale-covers-proper-henselian"
kind = "theorem"
title = "Finite étale covers over a proper henselian pair"
order = 357
lean = ["AlgebraicGeometry.Scheme.isEquivalence_pullback_finiteEtale_of_henselianRing", "AlgebraicGeometry.Etale.bijective_cohomologyMap_one_constantSheaf_of_henselianRing"]
+++
Let $(B,J)$ be a [henselian pair](stacks:09XE), let $Y$ be [proper](stacks:01W1) over $B$, and put
$Y_0=Y\times_{\operatorname{Spec}B}\operatorname{Spec}(B/J)$. Then
restriction is an equivalence between the categories of [finite](stacks:01WH) [étale](stacks:02GI)
[schemes](stacks:01IJ) over $Y$ and over $Y_0$,

$$
\textit{F\'Et}_Y\xrightarrow{\sim}\textit{F\'Et}_{Y_0}.
$$

Consequently, for a finite abelian group $M$,

$$
H^1(Y,\underline M)\xrightarrow{\sim}H^1(Y_0,\underline M).
\tag{4.8}
$$
