+++
id = "proposition-smooth-purity-finite-coefficients"
kind = "proposition"
title = "Smooth purity with finite coefficients"
order = 759
lean = ["AlgebraicGeometry.Etale.nonempty_iso_rightDerivedUpperShriek_twistShift", "AlgebraicGeometry.Etale.smoothPurityIso"]
uses = ["definition-constructible-sheaves", "proposition-composition-open-restriction-compactifications-f", "proposition-exceptional-inverse-image-smooth-morphism", "definition-compactification-refinement"]
+++
Let $A$ be any finite admissible coefficient ring, and let
$f:X\to Y$ be [smooth](stacks:01V5) of pure [relative dimension](stacks:02NJ) $d$.
For $K\in D^b_{\mathrm{ctf}}(Y_{\mathrm{pro}\acute{e}t},A)$ there is a canonical
isomorphism, natural in $K$,

$$
f_A^{*}K(d)[2d]
\xrightarrow{\ \gamma_{f,A}(K)\ }f_A^{!}K.
\tag{9.15}
$$
