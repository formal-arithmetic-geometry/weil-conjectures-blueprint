+++
id = "proposition-compatibility-purity-change-coefficients"
kind = "proposition"
title = "Compatibility of purity with change of coefficients"
order = 812
lean = ["AlgebraicGeometry.Etale.map_smoothPurityIso_hom_comp", "AlgebraicGeometry.Etale.map_smoothPurityTrace"]
uses = ["definition-small-pro-etale-site", "definition-constructible-sheaves", "definition-underived-base-change-map", "definition-derived-base-change-map", "definition-torsion-sheaves", "lemma-acyclic-resolutions", "theorem-cohomology-curves", "lemma-finiteness-small-etale-topoi", "proposition-proper-base-change-projective-line", "theorem-proper-base-change-classical-pro", "proposition-composition-open-restriction-compactifications-f", "proposition-exceptional-inverse-image-smooth-morphism", "proposition-smooth-purity-finite-coefficients", "definition-trace-map", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "definition-relative-picard-functor", "lemma-finite-direct-images", "lemma-finite-morphisms-cohomology"]
+++
Let $f:X\to Y$ be [smooth](stacks:01V5) of pure [relative dimension](stacks:02NJ) $d$, let
$\Lambda\to\Lambda'$ be one of the coefficient maps $A\to B$ of finite rings,
$\mathcal O_E\to\mathcal O_E/\ell^n$, $\mathcal O_E\to E$ and
$\mathbf Z_\ell\to\overline{\mathbf Q}_\ell$ of
Proposition [proposition-six-operations-change-coefficients], and let
$K\in D^b_{\mathrm{ctf}}(Y,\Lambda)$. Then the change-of-coefficients isomorphism
$(f^!K)_{\Lambda'}\to f^!(K_{\Lambda'})$ carries
$(\gamma_{f,\Lambda}(K))_{\Lambda'}$ to $\gamma_{f,\Lambda'}(K_{\Lambda'})$, the
sources being identified by the [change-of-coefficients isomorphism](@definition-change-of-coefficients-maps) for $f^*$.
For the coefficient maps other than $\mathbf Z_\ell\to\overline{\mathbf Q}_\ell$ the same holds for the
[trace maps](@definition-trace-map): the [change-of-coefficients isomorphism](@definition-change-of-coefficients-maps) for
[$Rf_!$](@proposition-construction-independence-rf-shriek) carries $(\operatorname{Tr}_{f,\Lambda}(K))_{\Lambda'}$ to
$\operatorname{Tr}_{f,\Lambda'}(K_{\Lambda'})$.
For $\mathbf Z_\ell\to\overline{\mathbf Q}_\ell$ the trace compatibility holds as well, since
$\operatorname{Tr}_f=\varepsilon_f\circ Rf_!(\gamma_f)$ and both factors commute with extension of
scalars; it is used in the proof of Theorem [theorem-poincare-duality], but Lean does not state it.
