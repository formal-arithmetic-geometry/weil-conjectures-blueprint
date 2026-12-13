+++
id = "proposition-determinant-weights-tensor-operations"
kind = "proposition"
title = "Determinant weights of tensor operations"
order = 1148
lean = ["Representation.exists_detWeight_eq_add_of_subquotient_tprod", "Representation.exists_isIrreducible_subquotient_tprod_detWeight_eq_add", "Representation.CompositionSeries.exteriorPower_detWeight", "AlgebraicGeometry.WeilGroup.detWeight_subquotient_exteriorPower", "AlgebraicGeometry.WeilGroup.detWeightMultiset_dual"]
uses = ["definition-determinant-weight", "definition-weil-representation"]
+++
Let $V$ and $V'$ be nonzero [Weil representations](@definition-weil-representation), let $A_1,\ldots,A_t$ be
the composition factors of $V$, and put $\gamma_a=\operatorname{dw}_\iota(A_a)$.

1. $\operatorname{DW}(V\otimes V')=\operatorname{DW}(V)+\operatorname{DW}(V')$.
2. $\operatorname{DW}(\bigwedge^rV)=\bigl\{\sum_an_a\gamma_a :
      0\le n_a\le\dim A_a,\ \sum_an_a=r\bigr\}$ for $0\le r\le\dim V$.
3. $\operatorname{DW}(V^\vee)=-\operatorname{DW}(V)$.
