+++
id = "lemma-representability-picard-functor"
kind = "lemma"
title = "Representability of the Picard functor"
order = 1547
lean = ["AlgebraicGeometry.isRepresentable_picardFunctor_aux"]
uses = ["definition-relative-picard-functor"]
+++
Let $k$ be separably closed and let $C/k$ be a [smooth](stacks:01V5) [proper](stacks:01W1) [connected](stacks:004S)
curve. The [fppf Picard functor](@definition-relative-picard-functor) [$\operatorname{Pic}_{C/k}$](@definition-relative-picard-functor) is represented
by a [scheme](stacks:01IJ) [locally of finite type](stacks:01T1) over $k$, which is covered by the
[open subschemes](stacks:01IO) representing the translates $M^{-1}F$, for
$M\in\operatorname{Pic}_{C/k}(k)$, of the chart $F$ of
Proposition [proposition-divisors-degree-g-open-chart], defined using
a point $P\in C(k)$.
