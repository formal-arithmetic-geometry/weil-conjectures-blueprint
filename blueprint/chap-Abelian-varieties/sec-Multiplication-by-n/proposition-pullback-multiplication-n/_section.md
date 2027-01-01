+++
id = "proposition-pullback-multiplication-n"
kind = "proposition"
title = "Pullback of invertible sheaves by {$[n]$}"
order = 1503
lean = ["AlgebraicGeometry.nonempty_iso_overPullback_npow", "AlgebraicGeometry.nonempty_iso_overPullback_npow_id"]
uses = ["definition-abelian-variety"]
+++
Let $A$ be an [abelian variety](@definition-abelian-variety) over $k$ and let $\mathcal L$ be an
[invertible sheaf](stacks:01CS) on $A$. For every integer $n\geq0$,

$$
[n]^*\mathcal L\simeq
\mathcal L^{\otimes n(n+1)/2}\otimes
([-1]^*\mathcal L)^{\otimes n(n-1)/2}.
$$

In particular $[n]^*\mathcal N\simeq\mathcal N^{\otimes n^2}$ if
$\mathcal N$ is [symmetric](@definition-abelian-variety).
