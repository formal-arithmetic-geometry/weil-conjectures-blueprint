+++
id = "prose-02-39"
kind = "hidden"
title = "Constructible sheaves (1)"
order = 142
+++
The six operations act on constructible complexes, and their finiteness
theorems are proved on the [étale site](stacks:021B). To use these theorems we show that
constructible pro-étale sheaves are [classical](@definition-classical-pro-etale-sheaves), so that they correspond to
constructible étale sheaves, and that the comparison preserves [finite Tor
amplitude](stacks:08FZ).

A sheaf of modules on [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site) is locally constant if it is trivialized by
a [pro-étale covering](@definition-small-pro-etale-site), and it is of finite presentation if its constant
models are finitely presented $\Lambda$-modules. Building on this, for Noetherian
$\Lambda$, a sheaf is constructible if, locally on $X$, there is a finite
partition into constructible locally closed strata such that it is [locally
constant](stacks:093Q) of finite type on each stratum. We write $\Cons(X,\Lambda)$ for the
category of constructible sheaves and $\Dbc(X,\Lambda)$ for the bounded
complexes with constructible cohomology sheaves. A complex $K$ has *Tor amplitude in $[a,b]$* if
$K\otimes^{\mathbf L}_{\Lambda_X}N$ has cohomology only in $[a,b]$ for every
sheaf $N$ of $\Lambda_X$-modules, and $D^b_{\mathrm{ctf}}(X,\Lambda)\subset\Dbc(X,\Lambda)$ consists of
the complexes of [finite Tor amplitude](stacks:08FZ). For a discrete ring these notions
agree with Definition [definition-constructible-sheaves], which is stated
for all coefficient rings in Section [sec-Constructibility] below. These conditions
refer only to [pro-étale covers](@definition-small-pro-etale-site), so the main step is to descend [torsors](stacks:03AH)
from pro-étale to [étale](stacks:02GI) covers.

A priori there could be more pro-étale local systems than étale
ones, since the covers are larger. For finite groups, however, there are not. Indeed, a
[torsor](stacks:03AH) under a finite group is described by a cocycle on one [pro-étale
affine](@definition-ind-etale-pro-etale-weakly) cover. That cover is a limit of [étale](stacks:02GI) covers and the group is
[classical](@definition-classical-pro-etale-sheaves), so the cocycle is defined at a finite stage. For $\mathbf Z_\ell$, by contrast, there
are more local systems, and this is the reason for using the [pro-étale
site](@definition-small-pro-etale-site). For example, over $\operatorname{Spec}\mathbf F_q$, a rank-one $\mathbf Z_\ell$-local system
on which Frobenius acts by a unit $u\in\mathbf Z_\ell^\times$ of infinite order is
trivialized by a [pro-étale cover](@definition-small-pro-etale-site) but by no [étale](stacks:02GI) one. Our comparison
therefore concerns only finite coefficients, and we study $\ell$-adic
local systems through their reductions.

What we use later is the case of a finite ring $A$. For such $A$,
Theorem [theorem-comparison-constructible-sheaves] and
Corollary [corollary-finite-tor-amplitude-under-comparison] identify the
category $D^b_{\mathrm{ctf}}(X,A)$ on the [pro-étale site](@definition-small-pro-etale-site) with the classical one.
