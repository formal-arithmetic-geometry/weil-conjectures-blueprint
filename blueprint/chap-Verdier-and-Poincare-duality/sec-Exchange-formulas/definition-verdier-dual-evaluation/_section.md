+++
id = "definition-verdier-dual-evaluation"
kind = "definition"
title = "Verdier dual and evaluation"
order = 828
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.PadicIntegersRingObj.dualizingComplex", "AlgebraicGeometry.ProEtale.dualizingComplex", "AlgebraicGeometry.ProEtale.CondensedRing.dualizingComplex", "AlgebraicGeometry.WeilComplex.dualizingComplex", "AlgebraicGeometry.Etale.verdierDual", "AlgebraicGeometry.ProEtale.CondensedRing.PadicIntegersRingObj.verdierDual", "AlgebraicGeometry.ProEtale.CondensedRing.verdierDual", "AlgebraicGeometry.ProEtale.verdierDual", "AlgebraicGeometry.WeilComplex.verdierDual", "AlgebraicGeometry.Etale.exists_commShift_isTriangulated_verdierDual", "AlgebraicGeometry.Etale.verdierDualDoubleDual", "AlgebraicGeometry.ProEtale.CondensedRing.PadicIntegersRingObj.verdierBiduality", "AlgebraicGeometry.ProEtale.CondensedRing.verdierBiduality"]
uses = ["definition-ind-etale-pro-etale-weakly", "proposition-etale-implications", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "definition-w-local-w-strictly-local", "example-locally-constant-functions-w-local", "lemma-extremally-disconnected-covers", "proposition-splitting-ind-etale-covers", "theorem-existence-contractible-covers", "theorem-pro-etale-refinements-weakly-etale", "proposition-pro-etale-affines-form-basis", "lemma-w-contractible-affines-projective", "definition-weak-contractibility", "proposition-comparison-morphism-inverse-image", "theorem-classical-sheaves-essential-image", "lemma-acyclicity-pulled-back-injectives", "theorem-bounded-below-cohomology-comparison", "lemma-comparison-direct-images-compatibilities", "proposition-comparison-immersions", "proposition-locally-constant-sheaves-finite-presentation", "proposition-pro-etale-site-separably-closed", "lemma-comparison-completed-coefficients", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "definition-derived-adic-completeness", "definition-constructible-sheaves", "definition-lisse-sheaves", "proposition-integral-constructibility-criterion", "lemma-constructible-sheaves", "lemma-descent-finite-coefficient-field", "lemma-lattices-after-finite-stratification", "lemma-integral-models", "definition-underived-base-change-map", "definition-derived-base-change-map", "definition-torsion-sheaves", "lemma-acyclic-resolutions", "theorem-cohomology-curves", "lemma-finiteness-small-etale-topoi", "proposition-proper-base-change-projective-line", "lemma-finite-morphisms", "lemma-finite-cover-projective-space", "theorem-proper-base-change-classical-pro", "corollary-cohomology-geometric-fibres", "proposition-proper-base-change-complete-integral", "proposition-comparison-etale-derived-category", "lemma-structure-integral-constructible-complexes", "proposition-composition-open-restriction-compactifications-f", "proposition-exceptional-inverse-image-smooth-morphism", "corollary-open-direct-image-over-field", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "definition-change-of-coefficients-maps", "proposition-sp-unique-adjoint", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection", "definition-relative-picard-functor", "theorem-riemann-roch-coherent-serre-duality", "lemma-coherent-base-change-invertible-sheaves", "theorem-picard-scheme-jacobian-over-separably", "corollary-torsion-jacobian-field-extension", "lemma-finite-direct-images", "lemma-cohomology-multiplicative-group", "proposition-p-torsion-smooth-proper-curve", "lemma-finite-morphisms-cohomology"]
+++
The *dualizing complex* and the *Verdier dual* are

$$
\omega_X=a_X^!\Lambda_s,\qquad
\mathbb D_XK=\cHom_{\Lambda_X}(K,\omega_X).
$$

Thus $\mathbb D_X:D(X_{\mathrm{pro}\acute{e}t},\Lambda)^{\mathrm{op}}\to
D(X_{\mathrm{pro}\acute{e}t},\Lambda)$ is an exact functor. The *double-dual
morphism*

$$
\delta_K:K\longrightarrow\mathbb D_X\mathbb D_XK
$$

is the tensor–Hom adjoint of the composite
$K\otimes^{\mathbf L}\mathbb D_XK\simeq\mathbb D_XK\otimes^{\mathbf L}K
\to\omega_X$ of the symmetry isomorphism, with its Koszul sign, and
evaluation.
