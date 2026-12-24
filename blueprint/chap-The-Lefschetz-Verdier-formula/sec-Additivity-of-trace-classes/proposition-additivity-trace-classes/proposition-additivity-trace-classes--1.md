+++
id = "proposition-additivity-trace-classes--1"
kind = "proposition"
title = "Additivity of trace classes (1)"
name_showing = false
order = 943002
aliases = ["bp-r287-1"]
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.traceClass_eq_add_of_distTriang"]
uses = ["definition-ind-etale-pro-etale-weakly--3", "lemma-stability--1", "lemma-stability--2", "lemma-stability--3", "lemma-stability--5", "definition-small-pro-etale-site--1", "proposition-topos-functoriality--2", "example-locally-constant-functions-w-local--1", "corollary-finite-quotients-their-transition-maps--3", "lemma-inverse-image-coefficient-sheaves--1", "lemma-constructible-sheaves--8", "lemma-integral-models--3", "proposition-proper-direct-image-constructible-complexes--4", "lemma-inverse-image-tensor-product--3", "theorem-f-shriek-ell-adic-coefficients--5", "proposition-six-operations-dctf--5", "proposition-six-operations-dctf--14", "definition-verdier-dual-evaluation--2", "definition-correspondence--1", "definition-correspondence--2", "definition-correspondence--3", "definition-trace-class-local-terms--1", "definition-compactification-refinement--1", "lemma-schematic-closure-uniqueness--1", "proposition-compactifying-union-two-opens--1", "lemma-affine-covers-dense-intersection--1", "lemma-affine-covers-dense-intersection--2"]
+++
Let $K'\xrightarrow{\varepsilon}K\xrightarrow{\eta}K''\to K'[1]$ be a distinguished
triangle in $D^b_{\mathrm{ctf}}(X,A)$, let $u$ be a cohomological correspondence on $(X,K)$,
and let $u'$ and $u''$ be cohomological correspondences on $(X,K')$ and $(X,K'')$ with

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
