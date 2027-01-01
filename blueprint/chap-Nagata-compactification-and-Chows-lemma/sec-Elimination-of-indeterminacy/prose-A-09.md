+++
id = "prose-A-09"
kind = "hidden"
title = "Elimination of indeterminacy (1)"
order = 1424
+++
Every modification in the proof of [Nagata's theorem](@theorem-nagata-s-compactification-theorem) is a [blow-up](stacks:01OG) whose
center avoids a fixed open, so that this open is not changed.
Here the open $U$ is the [scheme](stacks:01IJ) being compactified, or a piece of it, and
only the boundary may be modified. For instance, the coordinate axes
minus the origin are disjoint closed subsets of
$U=\mathbf A^2\setminus\{0\}$, but their closures in $\mathbf A^2$ meet at
the origin. The [blow-up](stacks:01OG) of the origin is an isomorphism over $U$, and in it
the strict transforms of the axes meet the exceptional line in the two
distinct points of slope $0$ and $\infty$, so they become disjoint.
Lemma [lemma-separation-closures] proves the same in general.

We use [blow-ups](stacks:01OG) rather than arbitrary [proper](stacks:01W1) modifications that are
isomorphisms over $U$, because a [blow-up](stacks:01OG) is given by an ideal. This
makes them easy to combine. Two of them are dominated by the [blow-up](stacks:01OG) of
the product ideal, and a composite is again a [blow-up](stacks:01OG)
(Lemma [lemma-products-composites-u-admissible-blow]). The ideal is
required to be of finite type, so that the [blow-up](stacks:01OG) is [proper](stacks:01W1).
