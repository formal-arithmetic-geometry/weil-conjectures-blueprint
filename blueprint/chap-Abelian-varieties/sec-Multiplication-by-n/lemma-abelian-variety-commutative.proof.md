+++
kind = "proof"
of = "lemma-abelian-variety-commutative"
order = 1499
+++
An [abelian variety](@definition-abelian-variety) is geometrically [reduced](stacks:01J0) because it is [smooth](stacks:01V5), and
[geometrically irreducible](stacks:0365) because the identity component of a [group
scheme](stacks:022S) over a field is [geometrically irreducible](stacks:0365) [Stacks, [0B7R](https://stacks.math.columbia.edu/tag/0B7R)] and $A$
is [connected](stacks:004S).

For commutativity, consider $h:A\times A\to A$,
$h(x,y)=xyx^{-1}y^{-1}$. It maps $A\times\{e\}$ to $e$. By
Lemma [lemma-rigidity], applied with the first factor as the
[proper](stacks:01W1) one, there are an open $V\ni e$ and $g:V\to A$ with
$h|_{A\times V}=g\circ\operatorname{pr}_2$. Composing with
$(e,\operatorname{id}):V\to A\times V$ gives $g=h(e,-)=e$, so $h=e$ on
$A\times V$. To pass from $A\times V$ to $A\times A$, we compare $h$
with the constant map $e$. Since $A\times A$ is [smooth](stacks:01V5), hence [reduced](stacks:01J0),
and [irreducible](stacks:004V), the nonempty open $A\times V$ is [scheme-theoretically
dense](stacks:01RB). Two maps to a [separated](stacks:01KK) [scheme](stacks:01IJ) that agree on a
[scheme-theoretically dense](stacks:01RB) open agree everywhere
(Lemma [lemma-uniqueness-maps-dense-open]). Hence $h=e$
[Stacks, [056D](https://stacks.math.columbia.edu/tag/056D), [01RH](https://stacks.math.columbia.edu/tag/01RH)].
