+++
id = "example-locally-constant-functions-w-local"
kind = "example"
title = "Locally constant functions"
order = 48
+++
Let $k'$ be a separably closed field, let $S=\varprojlim_iS_i$ be a
[profinite set](stacks:08ZX) written as a limit of finite sets, and let $R=LC(S,k')$ be
the ring of locally constant functions $S\to k'$. Then
$R=\varinjlim_ik'^{\,S_i}$, and $\operatorname{Spec}(k'^{\,S_i})$ is the
finite discrete set $S_i$, so $\operatorname{Spec}(R)=\varprojlim_iS_i=S$:
the point $s\in S$ is the maximal ideal of functions vanishing at $s$.
Every point is closed and is its own component, so $R$ is [w-local](@definition-w-local-w-strictly-local) with
$\pi_0(\operatorname{Spec}(R))=S$. The [local ring](stacks:07BI) at $s$ is the colimit
of the [local rings](stacks:07BI) $k'$ of the $k'^{\,S_i}$ at the image of $s$, that is,
$k'$, which is [strictly henselian](stacks:04GF). Thus $R$ is [w-strictly local](@definition-w-local-w-strictly-local): it is the
family of copies of $\operatorname{Spec}k'$ indexed by $S$. It is
[w-contractible](@definition-w-local-w-strictly-local) exactly when $S$ is [extremally disconnected](@definition-w-local-w-strictly-local). In this example
the definitions are statements about $S$ alone.
