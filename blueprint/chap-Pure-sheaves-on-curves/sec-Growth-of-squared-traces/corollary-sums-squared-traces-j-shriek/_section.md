+++
id = "corollary-sums-squared-traces-j-shriek"
kind = "corollary"
title = "Sums of squared traces of $j_!$ and $j_*$"
order = 1214
lean = ["AlgebraicGeometry.WeilSheaf.l2Weight_extensionByZero_eq_and_l2Weight_directImage_eq"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "definition-weights", "definition-middle-extension", "definition-growth-squared-traces", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness"]
+++
Let $j:U_0\hookrightarrow X_0$ be a dense open of a [smooth](stacks:01V5) [geometrically
connected](stacks:0362) [affine](stacks:01HW) curve, and let $\mathcal G$ be a nonzero [pure](@definition-weights) [lisse](@definition-lisse-sheaves)
[Weil sheaf](@definition-weil-structure) of weight $w$ on $U_0$. Then

$$
\nu(j_!\mathcal G)=\nu(j_*\mathcal G)=w.
$$
