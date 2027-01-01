+++
id = "corollary-trace-functions-direct-image-compact"
kind = "corollary"
title = "Trace functions and direct image with compact support"
order = 1025
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.weilShriekTraceFunction"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "proposition-proper-direct-image-constructible-complexes", "lemma-inverse-image-tensor-product", "proposition-composition-base-change-rf-shriek", "proposition-six-operations-dctf", "proposition-sp-unique-adjoint", "definition-weil-structure", "definition-correspondence", "definition-trace-function", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-passing-schematic-closure", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
Let $f_0:X_0\to Y_0$ be a morphism of [separated](stacks:01KK) $\mathbf F_q$-[schemes](stacks:01IJ)
[of finite type](stacks:01T1), with geometric base change $f:X\to Y$, and let
$(K,\phi)$ be a [Weil complex](@definition-weil-structure) on $X$ with $K\in D^b_{\mathrm{ctf}}(X,\Lambda)$ for an
admissible $\Lambda$. Give $Rf_!K\in D^b_{\mathrm{ctf}}(Y,\Lambda)$ the Weil
structure induced by $\phi$ (after Definition [definition-weil-structure]).
Then for every $m\geq1$ and $y\in Y_0(\mathbf F_{q^m})$,

$$
t_{Rf_!K,m}(y)=\sum_{\substack{x\in X_0(\mathbf F_{q^m})\\ f_0(x)=y}}
t_{K,m}(x).
$$
