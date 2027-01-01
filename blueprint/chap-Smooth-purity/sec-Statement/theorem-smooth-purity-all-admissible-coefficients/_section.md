+++
id = "theorem-smooth-purity-all-admissible-coefficients"
kind = "theorem"
title = "Smooth purity for all admissible coefficients"
order = 731
uses = ["definition-ind-etale-pro-etale-weakly", "proposition-etale-implications", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "proposition-pro-etale-site-separably-closed", "corollary-finite-quotients-their-transition-maps", "definition-tate-twists", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection", "definition-relative-picard-functor"]
+++
Let $f:X\to Y$ be [smooth](stacks:01V5) of pure [relative dimension](stacks:02NJ) $d$. For every
admissible coefficient ring $\Lambda\in\{A,\mathbf Z_\ell,\mathcal O_E,\mathbf Q_\ell,E,\overline{\mathbf Q}_\ell\}$,
with $A$ finite, there are isomorphisms, natural in $K\in D^b_{\mathrm{ctf}}(Y,\Lambda)$,

$$
\gamma_f(K):
f^{*}K(d)[2d]\xrightarrow{\sim}f^{!}K,
\tag{9.2}
$$

with the following properties.

1. If $f$ is the projection $p:\mathbf A^1_Y\to Y$ and $\Lambda\neq\overline{\mathbf Q}_\ell$, then
   $\varepsilon_p(\Lambda_Y)\circ Rp_!\bigl(\gamma_p(\Lambda_Y)\bigr)$ is the
   [trace map](@definition-trace-map-affine-line) (9.1). Over $\overline{\mathbf Q}_\ell$, $\gamma_{f,\overline{\mathbf Q}_\ell}$ is instead the
   extension of scalars of the integral orientation followed by the tensor map $\mu$
   (see (4) and the construction in Subsection [subsec-Field-coefficients]).
2. For $g:Y'\to Y$ as in
   Definition [definition-exceptional-base-change-map], with exceptional
   base change map $\beta:g'^*f^!K\to f'^!g^*K$, we have
   $\beta\circ g'^*\gamma_f(K)=\gamma_{f'}(g^*K)$, the sources being
   identified by $g'^*f^*\simeq f'^*g^*$.
3. For a [smooth](stacks:01V5) morphism $h:Y\to Z$ of pure [relative dimension](stacks:02NJ) $e$ and
   $K\in D^b_{\mathrm{ctf}}(Z,\Lambda)$, the map $\gamma_{h\circ f}(K)$ is the composite of
   $f^*(\gamma_h(K))(d)[2d]$ and $\gamma_f(h^!K)$, the sources being identified
   by $(h\circ f)^*\simeq f^*h^*$ and the targets by the composition
   isomorphism $f^!h^!\simeq(h\circ f)^!$ of
   Proposition [proposition-composition-open-restriction-compactifications-f](1).
4. For each of the coefficient maps $\Lambda\to\Lambda'$ given by a map $A\to B$ of
   finite rings, $\mathcal O_E\to\mathcal O_E/\ell^n$, $\mathcal O_E\to E$ and
   $\mathbf Z_\ell\to\overline{\mathbf Q}_\ell$, the
   change-of-coefficients isomorphism $(f^!K)_{\Lambda'}\to f^!(K_{\Lambda'})$
   of Proposition [proposition-six-operations-change-coefficients] carries $(\gamma_{f,\Lambda}(K))_{\Lambda'}$ to
   $\gamma_{f,\Lambda'}(K_{\Lambda'})$, the sources being identified by the
   [change-of-coefficients isomorphism](@definition-change-of-coefficients-maps) for $f^*$.

*Implementation note.* In the formalisation the orientation is built
from Lean's Kummer boundaries $\partial\kappa$, whose images after forgetting supports are $-c_1$, so
Lean's Kummer-oriented isomorphism $\gamma^{\mathrm{Lean}}_f$ is $(-1)^d$ times the $\gamma_f$ of
this theorem. For finite, $\mathcal O_E$ and $E$ coefficients the $\gamma_f$ here is Lean's `standardSmoothPurityIso`:
$\gamma_f=\gamma^{\mathrm{std}}_f=(-1)^d\gamma^{\mathrm{Lean}}_f$. Over $\overline{\mathbf Q}_\ell$ Lean only has the Kummer-oriented orientation (`smoothOrientation`, `IsCanonicalSmoothOrientation`), which is $(-1)^d\gamma_{f,\overline{\mathbf Q}_\ell}(\overline{\mathbf Q}_{\ell,Y})$.
