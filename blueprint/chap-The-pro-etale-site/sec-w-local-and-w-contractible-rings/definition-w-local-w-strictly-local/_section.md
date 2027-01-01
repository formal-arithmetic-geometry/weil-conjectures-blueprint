+++
id = "definition-w-local-w-strictly-local"
kind = "definition"
title = "w-local, w-strictly local and w-contractible rings"
order = 43
lean = ["ExtremallyDisconnected", "IsWLocalRing", "WLocalSpace", "IsWStrictlyLocalRing", "IsWContractibleRing"]
+++
A topological space is *[extremally disconnected](stacks:08YI)* if the closure of
every open subset is open. A [spectral space](stacks:08YG) $T$ is *w-local* if its set $T^c$ of closed
points is closed and every point specializes to exactly one closed
point. A ring $R$ is w-local if $\operatorname{Spec}(R)$ is w-local.
It is *w-strictly local* if it is w-local and
$R_{\mathfrak m}$ is [strictly henselian](stacks:04GF) for every maximal ideal
$\mathfrak m$. It is *w-contractible* if it is w-strictly local
and the [profinite space](stacks:08ZX) $\pi_0(\operatorname{Spec}(R))$ is
[extremally disconnected](stacks:08YI).
