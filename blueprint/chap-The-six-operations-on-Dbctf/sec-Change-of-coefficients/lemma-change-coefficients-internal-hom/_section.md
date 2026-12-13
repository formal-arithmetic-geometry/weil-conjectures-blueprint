+++
id = "lemma-change-coefficients-internal-hom"
kind = "lemma"
title = "Change of coefficients for internal Hom"
order = 643
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.isIso_ihomComparison_constructibleExtendScalars", "AlgebraicGeometry.ProEtale.CondensedRing.isIso_ihomComparison_derivedExtendScalarsSubfield"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "proposition-pro-etale-site-separably-closed", "lemma-constructible-sheaves", "lemma-descent-finite-coefficient-field", "proposition-six-operations-dctf"]
+++
For each map $\Lambda\to\Lambda'$ listed above and all
$K,L\in D^b_{\mathrm{ctf}}(X,\Lambda)$, the map
$\cHom(K,L)_{\Lambda'}\to\cHom(K_{\Lambda'},L_{\Lambda'})$ of
Definition [definition-change-of-coefficients-maps](6) is an
isomorphism.
