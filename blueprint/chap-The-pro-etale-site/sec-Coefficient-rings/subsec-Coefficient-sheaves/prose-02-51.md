+++
id = "prose-02-51"
kind = "hidden"
title = "Coefficient sheaves (1)"
order = 177
+++
A [profinite set](stacks:08ZX) $S$ defines a pro-étale [scheme](stacks:01IJ)
$\operatorname{Spec}LC(S,\mathbf Z)$ over $\mathbf Z$, where
$LC(S,\mathbf Z)$ is the ring of locally constant functions. The functor
$S\mapsto\operatorname{Spec}LC(S,\mathbf Z)$ is continuous and preserves
finite limits, as one checks on finite quotients of $S$, so it induces a
[morphism of topoi](stacks:00XA) $\Sh((\operatorname{Spec}\mathbf Z)_{\mathrm{pro}\acute{e}t})\to
\Sh(*_{\mathrm{pro}\acute{e}t})$ [Stacks, [00X6](https://stacks.math.columbia.edu/tag/00X6)]. Composing with the structure morphism of
$X$, we obtain

$$
p_X:\Sh(X_{\mathrm{pro}\acute{e}t})\longrightarrow\Sh(*_{\mathrm{pro}\acute{e}t}),
$$

and for a condensed ring $\Lambda$ we write $\Lambda_X=p_X^*\Lambda$.
For a morphism $f:X\to Y$ we have $p_Y\circ f=p_X$, and hence a canonical
isomorphism $f^{-1}\Lambda_Y\simeq\Lambda_X$, compatible with identities
and composition. Likewise, a morphism $\Lambda\to\Lambda'$ of condensed
rings pulls back to $\Lambda_X\to\Lambda'_X$, which defines extension of
scalars $\Lambda'_X\otimes_{\Lambda_X}-$ from $\Lambda_X$-modules to
$\Lambda'_X$-modules on [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site). Thus both pullback along morphisms
and change of coefficients are obtained from $p_X^*$.

The next lemma identifies these rings with the completed coefficient
rings of classical $\ell$-adic cohomology.
