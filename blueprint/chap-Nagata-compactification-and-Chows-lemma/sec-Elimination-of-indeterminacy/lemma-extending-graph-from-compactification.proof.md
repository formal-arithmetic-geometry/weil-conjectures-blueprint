+++
kind = "proof"
of = "lemma-extending-graph-from-compactification"
order = 1450
uses = ["lemma-schematic-closure-uniqueness", "definition-admissible-blow-up", "definition-strict-transform", "theorem-elimination-indeterminacy"]
+++
The map $\psi$ is the projection to $M$ of the closure of the graph of
$V\to M$. By [elimination of indeterminacy](@theorem-elimination-indeterminacy) this closure becomes an open
of a [blow-up](stacks:01OG) of $Y$, and $\psi$ is [proper](stacks:01W1) because the graph is closed.

Let $G$ be the schematic closure of the graph of $V\to M$ in
$Y\times_SM$. Its projection to $Y$ is [separated](stacks:01KK) [of finite type](stacks:01T1),
and it is an isomorphism over $V$. By
Theorem [theorem-elimination-indeterminacy], after a $V$-[admissible blow-up](@definition-admissible-blow-up)
$Y'\to Y$ its [strict transform](@definition-strict-transform) $G'$ is an open $V'\subseteq Y'$.
This [strict transform](@definition-strict-transform) is the closure of the graph of $V\to M$ in
$Y'\times_SM$, since both are the closure of the same graph outside
the [exceptional divisor](stacks:01OG) [Stacks, [0F3Y](https://stacks.math.columbia.edu/tag/0F3Y)]. So $G'$ is closed in
$Y'\times_SM$, and since the projection of $Y'\times_SM$ to $M$ is [proper](stacks:01W1),
the map $V'\simeq G'\to M$ is [proper](stacks:01W1). It remains to identify the inverse image of $V$. For this, note that over $V\subseteq M$ the graph
of the inclusion $V\to Y'$ is already closed in $Y'\times_SV$, because
$Y'$ is [separated](stacks:01KK) over $S$. The inverse image of $V$ under $\psi$ is
therefore this graph, that is, $V$ itself. See also [Stacks, [0F3Z](https://stacks.math.columbia.edu/tag/0F3Z)].
