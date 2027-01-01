+++
id = "lemma-triviality-fibres"
kind = "lemma"
title = "Triviality on fibres"
order = 1478
lean = ["AlgebraicGeometry.nonempty_iso_unit_fiber_snd_iff_and_isClosed"]
+++
Let $P$ be a [proper](stacks:01W1) geometrically [integral](stacks:01OK) $k$-[scheme](stacks:01IJ), let $T$ be a
$k$-[scheme](stacks:01IJ) [of finite type](stacks:01T1), let $f:P\times T\to T$ be the projection,
and let $\mathcal L$ be an [invertible sheaf](stacks:01CS) on $P\times T$. For $t\in T$
write $P_t=P\times_k\kappa(t)$ and $\mathcal L_t=\mathcal L|_{P_t}$.

1. $\mathcal L_t$ is trivial if and only if $H^0(P_t,\mathcal L_t)\ne0$
   and $H^0(P_t,\mathcal L_t^{-1})\ne0$.
2. The set of $t\in T$ such that $\mathcal L_t$ is trivial is closed.
