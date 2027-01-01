+++
id = "lemma-passing-schematic-closure"
kind = "lemma"
title = "Passing to the schematic closure"
order = 1415
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.isIso_boundedConstructibleOpenImmersionLowerShriekRefinementPushforward", "AlgebraicGeometry.ProEtale.CondensedRing.isIso_boundedConstructibleOpenImmersionLowerShriekRefinementPushforward_padicAlgCl", "AlgebraicGeometry.ProEtale.CondensedRing.isIso_boundedConstructibleOpenImmersionLowerShriekRefinementPushforward_padicIntegers", "AlgebraicGeometry.ProEtale.CondensedRing.ContinuousMapRingObj.boundedConstructibleLowerShriekRefinementIso", "AlgebraicGeometry.ProEtale.CondensedRing.boundedConstructibleLowerShriekRefinementIso", "AlgebraicGeometry.ProEtale.CondensedRing.PadicIntegersRingObj.boundedConstructibleLowerShriekRefinementIso"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "proposition-pro-etale-site-separably-closed", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "lemma-inverse-image-tensor-product", "proposition-sp-unique-adjoint", "definition-compactification-refinement"]
+++
Let $X\xrightarrow{j}\overline X\xrightarrow{p}S$ be any
[compactification](@definition-compactification-refinement) with $\overline X$ [Noetherian](stacks:01OV), and let
$i:Z\hookrightarrow\overline X$ be the
schematic closure of $X$, with $j_Z:X\hookrightarrow Z$ the induced
[open immersion](stacks:01IO). For a condensed coefficient ring $\Lambda$, we use the
pullbacks of its coefficient sheaf to these [schemes](stacks:01IJ) as coefficients. For every
$K\in D(X_{\mathrm{pro}\acute{e}t},\Lambda_X)$ there are canonical identifications

$$
j_!K\simeq i_*j_{Z,!}K,\qquad
Rp_*j_!K\simeq R(p\circ i)_*j_{Z,!}K.
$$
