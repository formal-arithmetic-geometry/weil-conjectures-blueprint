+++
id = "proposition-additivity-trace-classes"
kind = "proposition"
title = "Additivity of trace classes"
order = 943
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.traceClass_eq_add_of_distTriang", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.traceClass_eq_add_of_isClosedImmersion", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.traceClass_eq_add_of_isPullback", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.traceClass_ofGraph_eq_add"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "proposition-proper-direct-image-constructible-complexes", "lemma-inverse-image-tensor-product", "proposition-composition-base-change-rf-shriek", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "proposition-sp-unique-adjoint", "definition-verdier-dual-evaluation", "definition-correspondence", "definition-trace-class-local-terms", "definition-pushforward-correspondence", "definition-frobenius-correspondences-their-operators", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-passing-schematic-closure", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
Let $c:C\to X\times X$ be a [correspondence](@definition-correspondence).

1. Let $K'\xrightarrow{\varepsilon}K\xrightarrow{\eta}K''\to K'[1]$ be a [distinguished
   triangle](stacks:0145) in [$D^b_{\mathrm{ctf}}(X,A)$](@definition-constructible-sheaves), let $u$ be a [cohomological correspondence](@definition-correspondence) on $(X,K)$,
   and let $u'$ and $u''$ be [cohomological correspondences](@definition-correspondence) on $(X,K')$ and $(X,K'')$ with
   $$
   u\circ c_2^*(\varepsilon)=c_1^!(\varepsilon)\circ u',\qquad
   u''\circ c_2^*(\eta)=c_1^!(\eta)\circ u.
   $$
   Suppose that there are no nonzero morphisms
   $$
   Rc_!A_C\to(K''\boxtimes\mathbb D_XK')[-1],\quad
   K'\boxtimes\mathbb D_XK\to(K''\boxtimes\mathbb D_XK')[-1],\quad
   K\boxtimes\mathbb D_XK''\to(K''\boxtimes\mathbb D_XK')[-1],\quad
   (K'\boxtimes\mathbb D_XK'')[1]\to R\Delta_{X*}\omega_X
   $$
   in $D^b_{\mathrm{ctf}}(X\times X,A)$. Then
   $$
   \operatorname{Tr}_c(u)=\operatorname{Tr}_c(u')+\operatorname{Tr}_c(u'')
   \quad\text{in }H^0(\Fix(c),\omega_{\Fix(c)}).
   $$
2. Let $i:Z\to X$ be a [closed immersion](stacks:01IO) with open complement $U$ such
   that $c_1^{-1}(Z)\subset c_2^{-1}(Z)$, let $K\in D^b_{\mathrm{ctf}}(X,A)$, and let
   $u$ be a [cohomological correspondence](@definition-correspondence) on $(X,K)$. Then
   $$
   \operatorname{Tr}_c(u)=\operatorname{Tr}_c(u_U)+\operatorname{Tr}_c(u_Z),
   $$
   where $u_U$ is the [cohomological correspondence](@definition-correspondence) on $K_U$ of
   Lemma [lemma-lift-correspondence-invariant-decomposition], and $u_Z$
   is the [pushforward](@definition-pushforward-correspondence) along $i$ and $C_Z\to C$ of the restriction
   $u_{|Z}$ of $u$ to $c_Z:C_Z=(c_1^{-1}(Z))_{\mathrm{red}}\to
Z\times Z$ (Lemma [lemma-closed-piece-pushforward]).
