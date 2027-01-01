+++
id = "definition-trace-morphism"
kind = "definition"
title = "Trace morphism"
order = 914
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.traceMap", "AlgebraicGeometry.ProEtale.CondensedRing.evaluationKernel"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "proposition-proper-direct-image-constructible-complexes", "lemma-inverse-image-tensor-product", "proposition-composition-base-change-rf-shriek", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "proposition-sp-unique-adjoint", "definition-verdier-dual-evaluation", "definition-correspondence", "lemma-external-duality-trace-morphism", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-passing-schematic-closure", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
In the setting of Lemma [lemma-external-duality-trace-morphism], let
$e_K:P_X\to R\Delta_{X*}\omega_X$ be adjoint to the evaluation
$\Delta_X^*P_X=K\otimes^{\mathbf L} \mathbb D_XK\to\omega_X$. The
*trace morphism* is the composite

$$
\mathcal H_c(K)\simeq c^!P_X\xrightarrow{c^!e_K}c^!R\Delta_{X*}\omega_X
\xrightarrow{\sim}Ri_{c*}d_c^!\omega_X
\simeq Ri_{c*}\omega_{\Fix(c)}
$$

of the second isomorphism of the lemma, $c^!e_K$, exceptional base
change for the [proper](stacks:01W1) map $\Delta_X$, and the composition of
[exceptional inverse images](@theorem-existence-exceptional-inverse-image) $d_c^!a_X^!=a_{\Fix(c)}^!$.
