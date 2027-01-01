+++
id = "proposition-compactness-proper-direct-image"
kind = "proposition"
title = "Compactness and proper direct image"
order = 497
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.isCompactObj_boundedConstructible_padicIntegersRingObj", "AlgebraicGeometry.ProEtale.CondensedRing.properLowerStarHypotheses_padicIntegersRingObj"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "proposition-pro-etale-site-separably-closed", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "definition-localizing-subcategory"]
+++
Every object of $D^b_{\mathrm{ctf}}(X,\mathcal O_E)=\Dbc(X,\mathcal O_E)$ is compact in
[$\Loc(D^b_{\mathrm{ctf}}(X,\mathcal O_E))$](@definition-localizing-subcategory), and for [proper](stacks:01W1) $p:X\to Y$ the functor
$Rp_*$ preserves direct sums of objects of [$\Loc(D^b_{\mathrm{ctf}}(X,\mathcal O_E))$](@definition-localizing-subcategory).
