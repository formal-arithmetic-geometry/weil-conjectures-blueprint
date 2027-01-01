+++
id = "corollary-determinant-weights"
kind = "corollary"
title = "Determinant weights"
order = 1114
lean = ["AlgebraicGeometry.WeilGroup.isPunctuallyPure_det_baseChange_iff", "Representation.detWeight_mul_of_mem_ker"]
uses = ["definition-determinant-weight", "definition-weil-representation"]
+++
Let $\mathcal V$ be a nonzero [lisse](@definition-lisse-sheaves) [Weil sheaf](@definition-weil-structure) of rank $r$ on a [smooth](stacks:01V5)
[geometrically connected](stacks:0362) curve.  Its determinant has finite geometric
monodromy and is [punctually pure](@definition-weights) of weight
$r\operatorname{dw}_\iota(\mathcal V)$. The number
[$\operatorname{dw}_\iota(\mathcal V)$](@definition-determinant-weight) does not depend on the choice of
$s$ or of a finite coefficient field over which $\mathcal V$ is defined.
