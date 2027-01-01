+++
id = "prose-06-17"
kind = "hidden"
title = "Finite coefficients (1)"
order = 589
+++
Let $A$ be a finite commutative $\ell$-primary ring and $f$ a [separated](stacks:01KK)
morphism [of finite type](stacks:01T1). We show that the right adjoint $f^!$ of
Theorem [theorem-existence-exceptional-inverse-image] preserves [$D^b_{\mathrm{ctf}}(-,A)$](@definition-constructible-sheaves)
(Theorem [theorem-f-shriek-finite-coefficients]). By the reduction at the start
of this chapter and by the previous section, we only have to show
that direct image along an [open immersion](stacks:01IO) $j$ preserves [finite Tor
amplitude](@definition-constructible-sheaves). The upper end of the [Tor amplitude](@definition-constructible-sheaves) grows by at most the
$\ell$-cohomological dimension $\operatorname{cd}_\ell(j)$ of
Definition [definition-cohomological-dimension]. This dimension is
finite for morphisms [of finite type](stacks:01T1) over $k$.

[Finite Tor amplitude](@definition-constructible-sheaves) cannot be checked on cohomology sheaves, since these
may have infinite [Tor dimension](stacks:08FZ) over $A$: for $A=\mathbf Z/\ell^2$, already the
[constant sheaf](stacks:093Q) $\mathbf F_\ell$ has infinite [Tor dimension](stacks:08FZ). We therefore obtain the Tor
bounds below from flat models. By [Stacks, [0F4M](https://stacks.math.columbia.edu/tag/0F4M)], every object of
[$D^b_{\mathrm{ctf}}(X,A)$](@definition-constructible-sheaves) is represented by a bounded complex of [constructible](@definition-constructible-sheaves) flat
$A$-sheaves. On the strata of a finite [stratification](stacks:09Y1), such a model is
locally a bounded complex of finite projective $A$-modules.
