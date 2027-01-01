+++
id = "prose-02-17"
kind = "hidden"
title = "Weakly contractible objects (1)"
order = 74
+++
On a topological space we check exactness at points, and on the [étale
site](stacks:021B) at [geometric points](stacks:03PO). On [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site), instead, we check exactness, and compute
limits and colimits, by evaluating on weakly contractible objects. Over
these objects we can compute in the ordinary [derived categories](stacks:05RU) of
sheaves of modules by taking sections. Until
Section [sec-Classical-sheaves], $\mathcal R$ denotes a sheaf of rings on
[$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site), for instance the pullback of a condensed ring
(Section [sec-Coefficient-rings]).

The main result is
Corollary [corollary-evaluation-weakly-contractible-objects]. On a weakly
contractible [affine](stacks:01HW) $W$, taking sections is exact and commutes with all
limits and colimits of module sheaves. Moreover, these functors, for all
such $W$, are jointly conservative.

Stalk functors behave worse. Indeed, a stalk functor is exact and commutes with
colimits, but not with infinite products. Moreover, products of sheaves on $X_{\acute{e}t}$
need not be exact either, because a section of a product of
surjections lifts in each factor only after its own refinement of the
cover, and infinitely many refinements cannot in general be made at once.
Evaluation at $W$ avoids both problems: it commutes with products because
limits of sheaves are computed on sections, and it is exact because covers of
$W$ split.

In the simplest case, $X$ a [geometric point](stacks:03PO), the [site](stacks:00VH) is that of [profinite
sets](stacks:08ZX) (Proposition [proposition-pro-etale-site-separably-closed], proved
in Subsection [subsec-Condensed-rings] below). The
weakly contractible affines are then the [extremally disconnected](@definition-w-local-w-strictly-local) ones, among
them $\beta(T^\delta)$ for a set $T$. Indeed, a surjection of [profinite sets](stacks:08ZX)
onto such an $S$ has a section by [Gleason's theorem](@proposition-gleason-s-theorem).
