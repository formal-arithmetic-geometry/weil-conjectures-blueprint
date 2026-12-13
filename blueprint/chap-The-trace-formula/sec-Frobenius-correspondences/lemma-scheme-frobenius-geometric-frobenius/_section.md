+++
id = "lemma-scheme-frobenius-geometric-frobenius"
kind = "lemma"
title = "Scheme Frobenius and geometric Frobenius"
order = 954
lean = ["AlgebraicGeometry.Etale.leftDerivedUpperStarGeometricFiberFrobeniusIso", "AlgebraicGeometry.Etale.leftDerivedUpperStarGeometricFiberFrobeniusIterateIso", "AlgebraicGeometry.Etale.leftDerivedUpperStarIterateHomIso_add_hom_app", "AlgebraicGeometry.Etale.weilDatumIterate_schemeFrobeniusForm_hom", "AlgebraicGeometry.ProEtale.CondensedRing.WeilBoundedConstructible.iterateStr_hom_eq_frobeniusCoefficientIterate", "AlgebraicGeometry.ProEtale.CondensedRing.WeilBoundedConstructible.globalOperator_graph_eq_pow", "AlgebraicGeometry.ProEtale.CondensedRing.WeilBoundedConstructible.globalOperator_eq_frobeniusCompactOperator", "AlgebraicGeometry.Etale.correspondenceOperator_iterateHom_geometricFiberFrobenius"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "proposition-proper-direct-image-constructible-complexes", "lemma-inverse-image-tensor-product", "theorem-f-shriek-ell-adic-coefficients", "definition-weil-structure", "definition-frobenius-operator", "definition-correspondence", "definition-action-correspondence", "definition-frobenius-correspondences-their-operators", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
Let $\operatorname{Fr}_X$ be the semilinear geometric Frobenius
of Definition [definition-weil-structure], and for a morphism
$\phi:\operatorname{Fr}_X^*K\to K$ put
$\phi_m=\phi\circ \operatorname{Fr}_X^*\phi\circ\cdots\circ(\operatorname{Fr}_X^{m-1})^*\phi$.
There are natural isomorphisms

$$
\kappa_m:(\Phi_X^m)^*K\xrightarrow{\sim}(\operatorname{Fr}_X^m)^*K
$$

compatible with iteration. For a [Weil structure](@definition-weil-structure)
$\phi:\operatorname{Fr}_X^*K\xrightarrow{\sim}K$, put
$\psi=\phi\kappa_1$. Then

$$
\psi_m=\phi_m\kappa_m,
\qquad T_{c_m}(\psi_m)=\operatorname{Frob}_{X,K}^{m},
$$

where $\operatorname{Frob}_{X,K}$ is the geometric Frobenius operator
on [compact cohomology](@proposition-construction-independence-rf-shriek) of
Definition [definition-frobenius-operator]. The same identity of
operators holds for an arbitrary morphism $(\operatorname{Fr}_X^m)^*K\to K$ in place
of $\phi_m$.
