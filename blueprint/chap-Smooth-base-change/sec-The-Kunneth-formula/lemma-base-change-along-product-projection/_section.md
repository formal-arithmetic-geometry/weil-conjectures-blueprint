+++
id = "lemma-base-change-along-product-projection"
kind = "lemma"
title = "Base change along a product projection"
order = 707
lean = ["AlgebraicGeometry.Etale.isIso_baseChangeHomologyMap_of_field"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "definition-derived-base-change-map", "proposition-six-operations-dctf"]
+++
Let $f:X\to Y$ be a morphism of [separated](stacks:01KK) $k$-[schemes](stacks:01IJ) [of finite type](stacks:01T1),
let $T$ be a [separated](stacks:01KK) $k$-[scheme](stacks:01IJ) [of finite type](stacks:01T1), and let
$M\in\Dbc(X,A)$.  Let
$p_X:X\times T\to X$ and $p_Y:Y\times T\to Y$ be the
projections.  Then the [base change map](@definition-pro-etale-base-change-map)

$$
p_Y^*Rf_*M\longrightarrow R(f\times\operatorname{id}_T)_*p_X^*M
$$

is an isomorphism.
