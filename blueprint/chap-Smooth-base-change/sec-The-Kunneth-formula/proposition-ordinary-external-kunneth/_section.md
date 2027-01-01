+++
id = "proposition-ordinary-external-kunneth"
kind = "proposition"
title = "Ordinary external Künneth"
order = 720
lean = ["AlgebraicGeometry.Etale.isIso_kunnethMap_of_isSepClosed", "AlgebraicGeometry.ProEtale.CondensedRing.isIso_prodLowerStarExternalProduct"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "proposition-six-operations-dctf", "definition-kunneth-map"]
+++
Let $f_i:X_i\to Y_i$, $i=1,2$, be morphisms of [separated](stacks:01KK) $k$-[schemes](stacks:01IJ) [of finite
type](stacks:01T1), and let $M_i\in D^b_{\mathrm{ctf}}(X_i,A)$. Then the [Künneth map](@definition-kunneth-map)
(8.3)

$$
Rf_{1*}M_1\boxtimes Rf_{2*}M_2
\longrightarrow R(f_1\times f_2)_*(M_1\boxtimes M_2)
$$

is an isomorphism.
