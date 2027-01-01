+++
id = "prose-04-14"
kind = "hidden"
title = "Torsion sheaves and acyclicity (3)"
order = 341
+++
If $\Lambda$ is torsion as an abelian group, it is
killed by the additive order of $1$, so every sheaf of $\Lambda$-modules
is [torsion](@definition-torsion-sheaves). The two descriptions of torsion in
Definition [definition-torsion-sheaves] agree. Indeed, the colimit is
taken in sheaves, and geometric stalks commute with colimits and finite
limits and detect isomorphisms, so the equivalence reduces to the case
of abelian groups.

[Torsion](@definition-torsion-sheaves) is a local condition on sections: every section is killed by an
integer after passing to an [étale](stacks:02GI) covering. However, the integer may vary
between members of the covering. For example, the
[constant sheaf](stacks:093Q) $\mathbf Q/\mathbf Z$ on a nonempty [scheme](stacks:01IJ) is [torsion](@definition-torsion-sheaves), but on the
disjoint union of countably many copies of the [scheme](stacks:01IJ) its sections
include $(1/2^n)_{n\geq1}$, which has infinite order.
