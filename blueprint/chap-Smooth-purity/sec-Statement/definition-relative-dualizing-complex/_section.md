+++
id = "definition-relative-dualizing-complex"
kind = "definition"
title = "Relative dualizing complex"
order = 733
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.PadicIntegersRingObj.boundedConstructibleDualizingComplex"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "proposition-pro-etale-site-separably-closed", "lemma-constructible-sheaves", "lemma-integral-models", "theorem-f-shriek-ell-adic-coefficients", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
For [smooth](stacks:01V5) $f:X\to Y$ and any admissible $\Lambda$, the
*relative dualizing complex* is

$$
\omega_f=f^{!}\Lambda_Y
\in D^b_{\mathrm{ctf}}(X,\Lambda).
\tag{9.3}
$$
