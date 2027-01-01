+++
id = "prose-09-01"
kind = "hidden"
title = "Smooth purity"
order = 724
+++
[Poincaré duality](@theorem-poincare-duality) for a [smooth](stacks:01V5) [variety](stacks:020D) $X$ of dimension $d$ pairs
$H^i_c(X,\Lambda)$ with $H^{2d-i}(X,\Lambda(d))$ through the cup product and a
trace map $H^{2d}_c(X,\Lambda(d))\to\Lambda$. If $a$ is the structure map of $X$,
such a trace map is the counit of $Ra_!\dashv a^!$, once we know that
$a^!\Lambda\simeq\Lambda_X(d)[2d]$. But Part I produces
$f^!$ (Theorem [theorem-exceptional-inverse-image]) as a right adjoint by Brown
representability, with no formula.

A formula exists on charts. Consider $f:X\to Y$ [smooth](stacks:01V5) of pure [relative
dimension](stacks:02NJ) $d$, and an [open subscheme](stacks:01IO) $U\subset X$ on which $f$ factors as an
[étale](stacks:02GI) map $e:U\to\mathbf A^d_Y$ followed by the projection $p_d$. With finite
coefficients $f^!K|_U\simeq e^*p_d^*K(d)[2d]$
(Proposition [proposition-exceptional-inverse-image-smooth-morphism]), and
under this isomorphism the counit is integration along $d$ affine lines. This
integration comes from the trace map of $\mathbf P^1$
(Proposition [proposition-adjunction-projective-line]), which sends the
class of a point to $1$. The question is then whether these chart descriptions
agree on overlaps.

In topology they need not. For a submersion $f:X\to Y$ of manifolds with fibres
of real dimension $m$, Verdier's theory gives
$f^!K\simeq f^*K\otimes\mathrm{or}_{X/Y}[m]$. Here the relative orientation
sheaf $\mathrm{or}_{X/Y}$ is [locally constant](stacks:093Q) of rank one, and it is trivial
exactly when $f$ can be oriented. A linear change of
coordinates $g$ acts on $H^m_c(\mathbf R^m)$ by the sign of $\det g$, and
since $\operatorname{GL}_m(\mathbf R)$ has two components, the local
identifications need not glue. For complex manifolds, by contrast,
$\operatorname{GL}_d(\mathbf C)$ is [connected](stacks:004S) and the orientation is canonical.

The same argument works for us on a chart. Indeed, a linear change of
coordinates multiplies the trace map of $\mathbf A^d$ by a locally constant
unit on $\operatorname{GL}_d$, and this unit is $1$ at the identity, hence
everywhere, since $\operatorname{GL}_d$ has [connected](stacks:004S) geometric fibres. So
every [vector bundle](stacks:062M) has a canonical trace map
(Proposition [proposition-purity-vector-bundles]). The trace map has source $H^{2d}_c(-,\Lambda(d))$, so the [Tate twist
$\Lambda(d)$](@definition-tate-twists) plays the role of the orientation sheaf. Over an
[algebraically closed](stacks:09GQ) field a compatible system of roots of unity
trivializes [$\Lambda(d)$](@definition-tate-twists), but not canonically, and over $\mathbf F_q$ the
twist is visible: there geometric Frobenius acts on [$\Lambda(1)$](@definition-tate-twists) by $q^{-1}$ (Section [sec-Weil-complexes]),
and this is where the factor $q^d$ in Weil's Poincaré duality comes from.

Connectedness of $\operatorname{GL}_d$ does not settle the gluing, because two
[étale](stacks:02GI) charts $U\to\mathbf A^d_Y$ differ by a map that need not be linear. We
therefore construct the isomorphism without charts, from the diagonal, in the
way a tubular neighbourhood linearizes a submanifold
(Section [sec-Finite-coefficients-3]).

The outcome, Theorem [theorem-smooth-purity-all-admissible-coefficients], is a
canonical isomorphism

$$
\gamma_f:f^*K(d)[2d]\xrightarrow{\sim}f^!K,
$$

natural in $K\in D^b_{\mathrm{ctf}}(Y,\Lambda)$ for every admissible $\Lambda$. It is
compatible with base change, composition and change of coefficients, and it
is normalized by the trace map of the affine line. This
statement is Deligne's [sga4, XVIII], where it is called Poincaré
duality.
