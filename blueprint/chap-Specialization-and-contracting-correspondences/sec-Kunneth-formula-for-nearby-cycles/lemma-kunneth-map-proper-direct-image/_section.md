+++
id = "lemma-kunneth-map-proper-direct-image"
kind = "lemma"
title = "The Künneth map and proper direct image"
order = 1650
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.NearbyCyclesModel.kunnethMap_comp_pushforwardExchange"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "definition-pro-etale-base-change-map"]
+++
Let $f:X\to X_1$ and $g:Y\to Y_1$ be [proper](stacks:01W1) morphisms of [separated](stacks:01KK)
$S$-[schemes](stacks:01IJ) [of finite type](stacks:01T1), and let $L\in D^b_{\mathrm{ctf}}(X_\eta,A)$
and $M\in D^b_{\mathrm{ctf}}(Y_\eta,A)$. Identify direct images of
external products by the [ordinary Künneth formula](@proposition-ordinary-external-kunneth), and direct images
of nearby cycles by the base change isomorphism for [proper](stacks:01W1) maps. Then
$R(f_s\times g_s)_*\Pi_{L,M}$ becomes
$\Pi_{Rf_{\eta*}L,Rg_{\eta*}M}$.
