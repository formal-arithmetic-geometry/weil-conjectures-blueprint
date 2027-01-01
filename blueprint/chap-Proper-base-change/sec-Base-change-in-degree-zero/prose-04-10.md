+++
id = "prose-04-10"
kind = "hidden"
title = "Base change in degree zero (2)"
order = 329
+++
The theorem is [Stacks, [0A0C](https://stacks.math.columbia.edu/tag/0A0C)]. At heart it is a statement about
connectedness: every [irreducible](stacks:004V) closed subset of a [scheme](stacks:01IJ) [proper](stacks:01W1)
over a [henselian pair](stacks:09XE) meets the closed fibre in a nonempty [connected](stacks:004S) subset.
This follows from Stein factorization and the
connectedness properties of [henselian pairs](stacks:09XE) [Stacks, [0A0B](https://stacks.math.columbia.edu/tag/0A0B)]; over a general
[affine](stacks:01HW) base, Stein factorization only produces an algebra integral over
$R$, but that suffices. A topological argument on [spectral spaces](stacks:08YG) then turns
connectedness into bijectivity of restriction for Zariski sheaves.

Passing to étale sheaves uses [finite](stacks:01WH) covers, which are harmless here: a
[finite](stacks:01WH) cover of $Z$ remains [proper](stacks:01W1) over $R$, so the connectedness statement also holds after
every [finite](stacks:01WH) cover. Given an [étale](stacks:02GI) covering of $Z$, we choose a [finite](stacks:01WH) surjection
$Z'\to Z$ that factors through the covering Zariski locally on $Z'$, and
sections then descend along $Z'\times_ZZ'\rightrightarrows Z'$
[Stacks, [09ZF](https://stacks.math.columbia.edu/tag/09ZF)].
