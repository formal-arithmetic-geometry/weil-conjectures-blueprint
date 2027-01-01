+++
id = "proposition-unbounded-functors-products"
kind = "proposition"
title = "Unbounded derived functors preserve products and limits"
name_showing = false
order = 100
lean = ["AlgebraicGeometry.ProEtale.RingSheaf.rightDerivedSections_rightDerivedLowerStarMod_preserve_products_and_derivedLimits"]
uses = ["definition-small-pro-etale-site", "proposition-topos-functoriality"]
+++
Let $U$ be an object of [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site) and $f:X\to Y$ a [morphism of
schemes](stacks:01IJ). The functor $R\Gamma(U,-)$, and the functor $Rf_*$ from
$D(X_{\mathrm{pro}\acute{e}t},\mathcal R)$ to the [derived category](stacks:05RU) of sheaves of
$f_*\mathcal R$-modules on [$Y_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site), are defined on the unbounded
[derived categories](stacks:05RU). They preserve products and derived inverse limits.
