+++
id = "lemma-sheaves-finite-support-finite-morphisms"
kind = "lemma"
title = "Sheaves with finite support"
order = 1602
lean = ["AlgebraicGeometry.Etale.subsingleton_H_of_isZero_upperStar", "AlgebraicGeometry.zero_dimensional_etale_cohomology", "AlgebraicGeometry.Etale.isZero_homology_rightDerivedGlobalSections_of_isZero_sheafFiber", "AlgebraicGeometry.Etale.bijective_globalSectionsUpperStarMap_of_dim_zero", "AlgebraicGeometry.IsCurve.bijective_cohomologyMap_of_topologicalKrullDim_le_zero"]
uses = ["definition-torsion-sheaves"]
+++
Let $F$ be a [classical](@definition-classical-pro-etale-sheaves) abelian sheaf supported on finitely many closed
points of a scheme $C$ of finite type over an algebraically closed field
$k$. Then $H^q(C,F)=0$ for $q>0$, and $H^0(C,F)$ is the direct sum of
the stalks of $F$ at these points; the pullback map on $H^0$ is an
isomorphism under algebraically closed extension of $k$.
