+++
id = "corollary-bounded-below-classical-complexes"
kind = "corollary"
title = "Bounded-below classical complexes"
order = 129
lean = ["AlgebraicGeometry.ProEtale.classicalDerivedEquivalence"]
uses = ["definition-small-pro-etale-site", "definition-classical-pro-etale-sheaves", "proposition-comparison-morphism-inverse-image"]
+++
[Classical](@definition-classical-pro-etale-sheaves) module sheaves form a [weak Serre subcategory](stacks:02MO), closed under
kernels, cokernels and extensions. There is an equivalence

$$
D^+_{\mathrm{class}}(X_{\mathrm{pro}\acute{e}t},\Lambda)
\simeq D^+(X_{\acute{e}t},\Lambda),
$$

with inverse functors [$R\nu_{X,*}$](@proposition-comparison-morphism-inverse-image) and [$\nu_X^*$](@proposition-comparison-morphism-inverse-image).
