+++
id = "proposition-jacobian-over-ground-field"
kind = "proposition"
title = "The Jacobian over the ground field"
order = 1565
lean = ["AlgebraicGeometry.exists_jacobian_descent", "AlgebraicGeometry.exists_commGrpObj_representableBy_picardFunctorDegree_pullback", "AlgebraicGeometry.JacobianTorsionDatum.nonempty"]
uses = ["definition-compactification-refinement", "definition-relative-picard-functor", "theorem-picard-scheme-jacobian-over-separably"]
+++
Let $C_0/k$ be a [smooth](stacks:01V5) [proper](stacks:01W1) [geometrically connected](stacks:0362) curve of [genus](stacks:0BY7)
$g$, and put $C=C_0\times_k\bar k$.
There is an [abelian variety](@definition-abelian-variety) $J_0/k$ of dimension $g$ representing the
degree-zero [relative Picard fppf sheaf](@definition-relative-picard-functor) of $C_0$. For every field
extension $k'/k$, the base change $J_0\times_kk'$ represents the degree-zero
[Picard sheaf](@definition-relative-picard-functor) of $C_0\times_kk'$; in particular $J_0\times_k\bar k$ represents
[$\operatorname{Pic}^0_{C/\bar k}$](@theorem-picard-scheme-jacobian-over-separably), and the canonical identification

$$
J_0(\bar k)=\operatorname{Pic}^0(C)
$$

is Galois-equivariant.
