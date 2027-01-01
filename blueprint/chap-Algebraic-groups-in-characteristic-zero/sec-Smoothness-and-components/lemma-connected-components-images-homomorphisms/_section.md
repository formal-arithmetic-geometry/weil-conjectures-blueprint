+++
id = "lemma-connected-components-images-homomorphisms"
kind = "lemma"
title = "Connected components and images of homomorphisms"
order = 1725
lean = ["AlgebraicGeometry.GrpObj.isIso_left_of_differential_bijective", "AlgebraicGeometry.GrpObj.lieEquivIdentityComponent", "AlgebraicGeometry.isClosed_range_of_isMonHom", "AlgebraicGeometry.GeneralLinearGroup.eq_of_le_of_lieSubalgebra_eq", "AlgebraicGeometry.exists_isMonHom_imageι"]
uses = ["lemma-schematic-closure-uniqueness"]
+++
Let $G$ be an algebraic group.

1. $G$ has finitely many [connected components](stacks:004S). Its
   identity component $G^\circ$ is an open, closed, [irreducible](stacks:004V) normal
   subgroup, the other components are its cosets, and
   $\operatorname{Lie}(G^\circ)=\operatorname{Lie}(G)$.
2. The image of a homomorphism $G\to G'$ of algebraic groups is a
   closed subgroup of $G'$.
3. If $G$ is [connected](stacks:004S) and $K\subseteq G$ is a closed subgroup [scheme](stacks:01IJ)
   with $\operatorname{Lie}(K)=\operatorname{Lie}(G)$, then $K=G$.
