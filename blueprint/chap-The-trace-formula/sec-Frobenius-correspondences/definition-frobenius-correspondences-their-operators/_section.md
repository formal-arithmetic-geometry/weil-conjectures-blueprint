+++
id = "definition-frobenius-correspondences-their-operators"
kind = "definition"
title = "Frobenius correspondences and their operators"
order = 952
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.IsModelFrobenius", "AlgebraicGeometry.ProEtale.CondensedRing.IsModelFrobenius.isFinite", "AlgebraicGeometry.ProEtale.CondensedRing.IsModelFrobenius.isUniversalHomeomorphism", "AlgebraicGeometry.Etale.FrobeniusCorrespondence", "AlgebraicGeometry.ProEtale.CondensedRing.frobeniusCoefficientIterate", "AlgebraicGeometry.ProEtale.weilDatumIterate", "AlgebraicGeometry.Etale.weilDatumIterate", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.globalOperator_ofGraph", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.ofGraph", "AlgebraicGeometry.ProEtale.CondensedRing.compactPullback", "AlgebraicGeometry.ProEtale.CondensedRing.frobeniusCompactOperator", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.globalOperator_frobeniusGraph", "AlgebraicGeometry.Etale.frobeniusCompactOperator", "AlgebraicGeometry.Etale.lowerShriekPullback", "AlgebraicGeometry.ProEtale.StrictWeilComplex.globalFrobenius", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.graphStalkMap", "AlgebraicGeometry.ProEtale.stalkFrobenius", "AlgebraicGeometry.Etale.frobeniusStalkMap"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "proposition-comparison-morphism-inverse-image", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "definition-constructible-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "definition-underived-base-change-map", "theorem-proper-base-change-classical-pro", "proposition-proper-direct-image-constructible-complexes", "lemma-inverse-image-tensor-product", "proposition-construction-independence-rf-shriek", "proposition-composition-base-change-rf-shriek", "proposition-forgetting-supports-composition", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "proposition-sp-unique-adjoint", "definition-weil-structure", "definition-frobenius-operator", "definition-correspondence", "definition-action-correspondence", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
Let $X_0/k_0$ be [separated](stacks:01KK) and [of finite type](stacks:01T1), and put
$X=X_0\times_{k_0}k$. Denote by $\Phi_X:X\to X$ the base change
of the $q$-power [scheme](stacks:01IJ) Frobenius of $X_0$. It is a [finite](stacks:01WH)
$k$-morphism and a [universal homeomorphism](stacks:04DD). A *Frobenius
correspondence* on $K$ is a morphism, not necessarily
invertible,

$$
\psi:\Phi_X^*K\longrightarrow K,
\qquad K\in D^b_{\mathrm{ctf}}(X,A).
$$

Its iterates are the morphisms

$$
\psi_m=\psi\circ\Phi_X^*\psi\circ\cdots\circ
(\Phi_X^{m-1})^*\psi:(\Phi_X^m)^*K\longrightarrow K.
$$

Let $c_m=(\operatorname{id}_X,\Phi_X^m):X\to X\times_sX$ be the graph
of $\Phi_X^m$. Since its first leg is the identity, $\psi_m$ is a
[cohomological correspondence](@definition-correspondence) on $(X,K)$ for $c_m$. Its operator on
[cohomology with compact support](@proposition-construction-independence-rf-shriek)
(Definition [definition-action-correspondence]) is the endomorphism

$$
T_{c_m}(\psi_m)
=R\Gamma_c(X,\psi_m)\circ(\Phi_X^m)^*,
$$

where $(\Phi_X^m)^*:R\Gamma_c(X,K)\to R\Gamma_c(X,(\Phi_X^m)^*K)$ is the
pullback map induced by the unit of $(\Phi_X^m)^*\dashv R(\Phi_X^m)_*$.
For $x\in X_0(\mathbf F_{q^m})$ let $\bar x:s\to X$ be the
associated fixed point. The stalk of $\psi_m$ at $\bar x$ is an endomorphism
$\psi_{m,\bar x}:K_{\bar x}\to K_{\bar x}$.
