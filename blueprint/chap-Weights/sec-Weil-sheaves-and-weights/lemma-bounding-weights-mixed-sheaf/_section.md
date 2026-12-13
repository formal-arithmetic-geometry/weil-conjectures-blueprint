+++
id = "lemma-bounding-weights-mixed-sheaf"
kind = "lemma"
title = "Bounding the weights of a mixed sheaf"
order = 1063
lean = ["AlgebraicGeometry.WeilSheaf.IsMixedOfWeightsAtMost.hasWeightsAtMost", "AlgebraicGeometry.WeilSheaf.IsMixedOfWeightsAtMost.of_hasWeightsAtMost"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "definition-weights"]
+++
A [mixed](@definition-weights) sheaf has [weights at most](@definition-weights) $w$ if and only if it is
[punctually of weights](@definition-weights) $\le w$.
