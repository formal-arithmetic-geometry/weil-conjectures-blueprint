+++
id = "theorem-weights-sums-squared-traces"
kind = "theorem"
title = "Weights and sums of squared traces"
order = 1211
lean = ["AlgebraicGeometry.WeilSheaf.l2Weight_eq_of_isPunctuallyPureOfWeight"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "definition-weights", "definition-growth-squared-traces"]
+++
Let $X_0/\mathbf F_q$ be a [smooth](stacks:01V5) [geometrically connected](stacks:0362) [affine](stacks:01HW) curve.
For every nonzero [pure](@definition-weights) [lisse](@definition-lisse-sheaves) [Weil sheaf](@definition-weil-structure) $\mathcal G$ of weight $w$,

$$
\nu(\mathcal G)=w.
$$
