+++
id = "lemma-closed-piece-pushforward"
kind = "lemma"
title = "The closed piece as a pushforward"
order = 940
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.upperStar_map_unit_comp_restrictedClosedPieceCoeff"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "proposition-proper-direct-image-constructible-complexes", "lemma-inverse-image-tensor-product", "proposition-composition-base-change-rf-shriek", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "proposition-sp-unique-adjoint", "definition-correspondence", "definition-pushforward-correspondence", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-passing-schematic-closure", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
In the situation of
Lemma [lemma-lift-correspondence-invariant-decomposition], put
$M=i^*K\in D^b_{\mathrm{ctf}}(Z,A)$, let $u_{|Z}$ be the restriction of $u$ to $c_Z$, a [cohomological
correspondence](@definition-correspondence) on $(Z,M)$, and let $u_Z$ be its pushforward along the [proper](stacks:01W1) maps $i$ and $i'$
(Definition [definition-pushforward-correspondence]), a [cohomological correspondence](@definition-correspondence) on $(X,K_Z)$. Then
$u_Z\circ c_2^*(\eta)=c_1^!(\eta)\circ u$ for the unit $\eta:K\to K_Z$, and $u_Z$ is the only
[cohomological correspondence](@definition-correspondence) on $(X,K_Z)$ with this property.
