+++
id = "lemma-vanishing-generic-points-principal-divisor"
kind = "lemma"
title = "Vanishing at the generic points of a principal divisor"
order = 1641
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.exists_dense_isZero_specializationDefect"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "definition-deformation-normal-bundle", "definition-compactification-refinement", "lemma-functoriality-deformation"]
+++
Suppose that $X$ is [normal](stacks:033I), that $Z\subset X$ is an effective principal Cartier
divisor, and that $i^*L=0$.  Then $C_{X,Z}(L)$ vanishes at every [generic
point](stacks:004X) of $Z$.
