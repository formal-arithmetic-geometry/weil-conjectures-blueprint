+++
id = "lemma-external-duality-trace-morphism"
kind = "lemma"
title = "External duality"
order = 911
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.isIso_kunnethVerdierMap", "AlgebraicGeometry.Etale.nonempty_iso_kunnethVerdier", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.verdierDualityIso", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.traceClassSource", "AlgebraicGeometry.Etale.nonempty_iso_derivedHom_rightDerivedUpperShriek_externalProduct"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "definition-constructible-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "proposition-proper-direct-image-constructible-complexes", "lemma-inverse-image-tensor-product", "proposition-composition-base-change-rf-shriek", "proposition-composition-open-restriction-compactifications-f", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "proposition-sp-unique-adjoint", "definition-verdier-dual-evaluation", "definition-correspondence", "lemma-kunneth-formula-compact-supports", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-passing-schematic-closure", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
Let $K\in D^b_{\mathrm{ctf}}(X,A)$, let $p_1,p_2:X\times X\to X$ be the
projections, and put $P_X=K\boxtimes \mathbb D_XK\in D^b_{\mathrm{ctf}}(X\times X,A)$. For a
[correspondence](@definition-correspondence) $c:C\to X\times X$ there are canonical isomorphisms

$$
P_X\xrightarrow{\sim}\cHom_A(p_2^*K,p_1^!K),
\qquad
\mathcal H_c(K):=\cHom_A(c_2^*K,c_1^!K)
\xrightarrow{\sim}c^!P_X.
$$
