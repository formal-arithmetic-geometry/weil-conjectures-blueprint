+++
id = "prose-04-09"
kind = "hidden"
title = "Base change in degree zero (1)"
order = 327
+++
For a [proper](stacks:01W1) morphism, the [underived base change map](@definition-underived-base-change-map) is an isomorphism
for every étale sheaf of sets, with no torsion hypothesis. The reason is
that, for a [proper](stacks:01W1) [scheme](stacks:01IJ) over a [henselian pair](stacks:09XE), restriction of sections to
the closed fibre is bijective
(Theorem [theorem-comparison-over-henselian-pair-degree]).

Recall that a pair $(R,I)$, with $I$
an ideal of the ring $R$, is *[henselian](stacks:04GF)* if $I$ is contained in the Jacobson radical of $R$
and Hensel's lemma holds for it: every factorization modulo $I$ of a
monic polynomial into coprime monic factors lifts to a factorization in
$R$ [Stacks, [09XE](https://stacks.math.columbia.edu/tag/09XE)]. A [local ring](stacks:07BI) with its maximal ideal
is a [henselian pair](stacks:09XE) exactly when it is [henselian](stacks:04GF). For example, a complete
[local ring](stacks:07BI) is [henselian](stacks:04GF).
