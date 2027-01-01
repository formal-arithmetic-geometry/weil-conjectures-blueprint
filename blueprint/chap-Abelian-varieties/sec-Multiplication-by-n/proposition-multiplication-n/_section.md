+++
id = "proposition-multiplication-n"
kind = "proposition"
title = "Multiplication by $n$"
order = 1506
lean = ["AlgebraicGeometry.surjective_npow_id", "AlgebraicGeometry.isFiniteLocallyFreeOfDegree_npow_id", "AlgebraicGeometry.finrankΓ_torsionSubgroupScheme", "AlgebraicGeometry.isFinite_npow_id", "AlgebraicGeometry.isFinite_torsionSubgroupScheme", "AlgebraicGeometry.etale_npow_id", "AlgebraicGeometry.etale_torsionSubgroupScheme"]
uses = ["definition-abelian-variety"]
+++
Let $A$ be an [abelian variety](@definition-abelian-variety) of dimension $g$ over $k$. For every
$n>0$, the morphism [$[n]$](@definition-abelian-variety) is surjective and finite locally free of
degree $n^{2g}$, and its kernel [$A[n]$](@definition-abelian-variety) has rank $n^{2g}$ over $k$. If
$n$ is invertible in $k$, then [$[n]$](@definition-abelian-variety) and $A[n]\to\operatorname{Spec}k$
are [finite](stacks:01WH) [étale](stacks:02GI).
