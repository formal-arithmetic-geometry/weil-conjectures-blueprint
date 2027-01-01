+++
kind = "proof"
of = "proposition-dense-compactifications-form-cofiltered-category"
order = 1420
uses = ["lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
A [common refinement](@definition-compactification-refinement) of two [compactifications](@definition-compactification-refinement) is the closure of $X$ in
their [fibre product](stacks:01JP), as in the example of $\mathbf A^2$ above. The
properties of morphisms then follow from density.

Given two [compactifications](@definition-compactification-refinement), let $Z$ be the schematic closure of the
image of $X$ in $\overline X_1\times_S\overline X_2$ under the diagonal map.
The map from $X$ is a [quasi-compact](stacks:01K3) [immersion](stacks:01IO), because over the open
$X\subseteq\overline X_1$ it is the graph of a morphism to $\overline X_2$, and $\overline X_2$ is
[separated](stacks:01KK) over $S$. By Lemma [lemma-schematic-closure-uniqueness], $X$ is an [open
subscheme](stacks:01IO) of $Z$ and is [scheme-theoretically dense](stacks:01RB) in $Z$. Since the
product is [proper](stacks:01W1) over $S$, the [scheme](stacks:01IJ) $Z$ and its projections are [proper](stacks:01W1).

The projections are [refinements](@definition-compactification-refinement), that is, $X$ is its own inverse image
in $Z$. By Lemma [lemma-schematic-closure-uniqueness] the
formation of the schematic closure commutes with restriction to opens.
Over $X\subseteq\overline X_1$ we may therefore compute it on the open
$X\times_S\overline X_2$. There the [immersion](stacks:01IO) is the graph of
$X\to\overline X_2$, which is closed, so the closure is this graph. This means that the inverse image of $X$
under the first projection is $X$, on which the first projection is the
identity. The same holds for the second projection. The assertion
for finite families follows by induction.

Let $h:\overline X'\to\overline X$ be a
morphism of [dense compactifications](@definition-compactification-refinement) restricting to the identity on
$X$. To see that $h$ is [proper](stacks:01W1), note that it factors through its graph.
This graph is closed in $\overline X'\times_S\overline X$ because
$\overline X$ is [separated](stacks:01KK) over $S$, and the projection of this product to
$\overline X$ is [proper](stacks:01W1) because $\overline X'$ is [proper](stacks:01W1) over $S$.

Next, the inclusion $X\to h^{-1}(X)$ is a section of the [separated](stacks:01KK) map
$h^{-1}(X)\to X$. It is therefore closed, as well as open. Since $X$ is
[schematically dense](stacks:01RB) in $\overline X'$, it is [schematically dense](stacks:01RB) in the
open $h^{-1}(X)$. A [closed subscheme](stacks:01IO) containing it must be all of
$h^{-1}(X)$, and we conclude that $h^{-1}(X)=X$. Two parallel morphisms
are equal by Lemma [lemma-uniqueness-maps-dense-open]. Finally, the
category is nonempty by [Nagata's theorem](@theorem-nagata-s-compactification-theorem). Since any two objects have a
common refinement and parallel morphisms are equal, it is cofiltered.
