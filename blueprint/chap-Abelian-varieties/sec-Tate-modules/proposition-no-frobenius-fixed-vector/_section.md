+++
id = "proposition-no-frobenius-fixed-vector"
kind = "proposition"
title = "No Frobenius-fixed vector"
order = 1515
lean = ["AlgebraicGeometry.IsAbelianVariety.eq_zero_of_mem_tateModule_of_forall_geometricFrobenius_fixed", "AlgebraicGeometry.IsAbelianVariety.eq_zero_of_galoisRepresentation_geometricFrobenius_pow_eq_self", "AlgebraicGeometry.IsAbelianVariety.eq_zero_of_map_geometricFrobenius_eq_self", "AlgebraicGeometry.IsAbelianVariety.eq_zero_of_rationalTateModuleGaloisMap_geometricFrobenius_pow_eq_self", "AlgebraicGeometry.IsAbelianVariety.bijective_rationalTateModuleGaloisMap_frobenius_sub_id", "AlgebraicGeometry.IsAbelianVariety.bijective_rationalTateModuleGaloisMap_geometricFrobenius_pow_sub_id", "AlgebraicGeometry.IsAbelianVariety.bijective_baseChange_rationalTateModuleGaloisMap_geometricFrobenius_pow_sub_id"]
uses = ["definition-abelian-variety", "lemma-abelian-variety-commutative", "definition-tate-module", "proposition-integral-tate-module"]
+++
Let $A_0/\mathbf F_q$ be an [abelian variety](@definition-abelian-variety), let
$A=A_0\times_{\mathbf F_q}\overline{\mathbf F}_q$, and let $F$
be geometric Frobenius on [$T_\ell A$](@definition-tate-module). For every $m>0$,

$$
(T_\ell A)^{F^m}=0,
\qquad (V_\ell A)^{F^m}=0.
$$

Consequently $F^m-1$ is an automorphism of the finite-dimensional
$\mathbf Q_\ell$-vector space [$V_\ell A$](@definition-tate-module), and hence of $V_\ell A\otimes_{\mathbf Q_\ell}E$ for every
field extension $E$ of $\mathbf Q_\ell$.
