+++
id = "lemma-covers-degree-prime-to-ell"
kind = "lemma"
title = "Covers of degree prime to $\\ell$"
order = 983
lean = ["AlgebraicGeometry.Etale.CurveLocalModel.nonempty_coverDatum", "AlgebraicGeometry.Scheme.exists_sylow_galoisCover_trivializing", "AlgebraicGeometry.exists_finite_smooth_cover_not_dvd_ramificationIdx"]
+++
Let $S$ be the strict localization of a [smooth](stacks:01V5) curve over the
[algebraically closed](stacks:09GQ) field $k$ at a closed
point $s$, and let $\mathcal F_1,\dots,\mathcal F_r$ be [finite locally
constant](stacks:093Q) sheaves on $(S-s)_{\acute{e}t}$. There is an integer $d_1$ prime to
$\ell$ with the following property. For every multiple $d$ of $d_1$ that
is prime to $\ell$ there is a [finite](stacks:01WH) [flat](stacks:01U3) morphism $S'\to S$ of degree $d$
such that

1. $S'$ is the strict localization of a [smooth](stacks:01V5) curve over $k$ at a
   closed point $s'$, and $s'$ is the only point of $S'$ over $s$; more
   precisely, $S'\to S$ is the base change of a [finite](stacks:01WH) [flat](stacks:01U3) morphism
   $C'\to C$ of [smooth](stacks:01V5) curves over $k$, where $C$ is an [étale](stacks:02GI)
   neighbourhood of $s$, which is [étale](stacks:02GI) away from $s$ and has a single
   point over $s$,
2. $S'-s'\to S-s$ is [finite](stacks:01WH) [étale](stacks:02GI), and
3. the monodromy of the pullback of each $\mathcal F_i$ to $S'-s'$
   factors through a finite $\ell$-group.
