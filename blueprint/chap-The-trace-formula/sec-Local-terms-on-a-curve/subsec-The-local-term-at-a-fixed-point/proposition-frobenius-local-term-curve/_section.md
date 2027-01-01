+++
id = "proposition-frobenius-local-term-curve"
kind = "proposition"
title = "The Frobenius local term on a curve"
order = 994
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.localTerm_traceClass_frobeniusGraph_eq_trace_of_smooth"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "proposition-six-operations-dctf", "definition-categorical-trace", "definition-correspondence", "definition-trace-class-local-terms", "definition-frobenius-correspondences-their-operators", "definition-compactification-refinement"]
+++
Let $X_0$ be a [smooth](stacks:01V5) curve over $k_0$, let
$X=X_0\times_{k_0}k$, let $K\in D^b_{\mathrm{ctf}}(X,A)$ and let
$\psi:(\Phi_X^m)^*K\to K$ be any morphism. For
$y\in X_0(\mathbf F_{q^m})$ one has

$$
\operatorname{LT}_y(\psi)
=\operatorname{tr}_A(\psi_{\bar y}\mid K_{\bar y}).
$$
