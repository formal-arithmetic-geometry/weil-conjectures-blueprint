+++
id = "definition-abelian-variety"
kind = "definition"
title = "Abelian variety"
order = 1496
lean = ["AlgebraicGeometry.IsAbelianVariety", "AlgebraicGeometry.isAbelianVariety_iff_geometricallyConnected", "AlgebraicGeometry.multiplicationBy", "AlgebraicGeometry.torsionSubgroupScheme", "AlgebraicGeometry.Scheme.Modules.IsSymmetric"]
+++
An *abelian variety* over $k$ is a [smooth](stacks:01V5) [proper](stacks:01W1) [geometrically
connected](stacks:0362) $k$-[group scheme](stacks:022S). If $A$ is an abelian variety, $[n]$
denotes multiplication by the integer $n$, and $A[n]=\ker[n]$ for $n>0$.
An [invertible sheaf](stacks:01CS) $\mathcal L$ on $A$ is *symmetric* if
$[-1]^*\mathcal L\simeq\mathcal L$.
