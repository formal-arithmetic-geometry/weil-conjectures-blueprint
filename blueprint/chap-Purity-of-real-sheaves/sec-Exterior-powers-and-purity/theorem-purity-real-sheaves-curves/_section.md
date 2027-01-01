+++
id = "theorem-purity-real-sheaves-curves"
kind = "theorem"
title = "Purity of real sheaves on curves"
order = 1169
lean = ["AlgebraicGeometry.WeilGroup.isPunctuallyPure_of_isConstituent_of_isReal", "AlgebraicGeometry.WeilSheaf.IsReal.exists_isPunctuallyPureOfWeight_cokernel_detWeight", "AlgebraicGeometry.WeilSheaf.IsReal.isMixed_of_isLisse"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "lemma-perfect-complexes-geometric-point", "definition-weights", "definition-determinant-weight", "definition-weil-representation", "definition-real-sheaves"]
+++
On a [smooth](stacks:01V5) [geometrically connected](stacks:0362) curve over $\mathbf F_q$, every
irreducible constituent of an $\iota$-[real](@definition-real-sheaves) [lisse](@definition-lisse-sheaves) [Weil sheaf](@definition-weil-structure) is
[punctually $\iota$-pure](@definition-weights) of weight equal to its [determinant weight](@definition-determinant-weight).
In particular, every $\iota$-[real](@definition-real-sheaves) [lisse](@definition-lisse-sheaves) [Weil sheaf](@definition-weil-structure) on the curve is [mixed](@definition-weights).
