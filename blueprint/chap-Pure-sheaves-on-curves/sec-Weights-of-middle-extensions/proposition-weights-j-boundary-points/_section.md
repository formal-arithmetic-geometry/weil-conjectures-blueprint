+++
id = "proposition-weights-j-boundary-points"
kind = "proposition"
title = "Weights of $j_*$ at the boundary points"
order = 1183
lean = ["AlgebraicGeometry.BoundaryDatum.frobeniusWeight_le_of_hasWeightsAtMost", "AlgebraicGeometry.WeilSheaf.IsLisse.hasWeightsAtMost_directImage"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "definition-weights", "definition-weil-representation", "definition-middle-extension"]
+++
Let $j:U_0\hookrightarrow X_0$ be a dense open of a [smooth](stacks:01V5)
[geometrically connected](stacks:0362) curve.  If a [lisse](@definition-lisse-sheaves) [Weil sheaf](@definition-weil-structure) $\mathcal F$ on
$U_0$ is [punctually of weights](@definition-weights) $\le a$, so is $j_*\mathcal F$ on
$X_0$.
