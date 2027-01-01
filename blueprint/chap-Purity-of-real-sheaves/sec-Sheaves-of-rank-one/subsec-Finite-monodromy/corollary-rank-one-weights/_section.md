+++
id = "corollary-rank-one-weights"
kind = "corollary"
title = "Rank-one weights"
order = 1110
lean = ["AlgebraicGeometry.WeilGroup.frobeniusWeight_eq_of_continuous", "AlgebraicGeometry.WeilGroup.IsLisse.isPunctuallyPure_of_finrank_eq_one", "AlgebraicGeometry.WeilGroup.frobeniusWeight_eq_of_deg_eq_one"]
uses = ["definition-weil-representation"]
+++
Every rank-one [lisse](@definition-lisse-sheaves) [Weil sheaf](@definition-weil-structure) on a [smooth](stacks:01V5) [geometrically connected](stacks:0362)
curve is [punctually $\iota$-pure](@definition-weights).  For $c=\chi(s)$ its weight is
$\lambda_\iota(c)=2\log_q|\iota(c)|$.
