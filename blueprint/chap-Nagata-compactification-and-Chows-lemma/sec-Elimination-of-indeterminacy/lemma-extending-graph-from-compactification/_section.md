+++
id = "lemma-extending-graph-from-compactification"
kind = "lemma"
title = "Extending a graph from a compactification"
order = 1449
lean = ["AlgebraicGeometry.Compactification.ProperExtension", "AlgebraicGeometry.Compactification.nonempty_properExtension"]
uses = ["definition-compactification-refinement"]
+++
Let $S$ be qcqs, let $M\to S$ be [separated](stacks:01KK) [of finite type](stacks:01T1), and let
$V\subseteq M$ be a [quasi-compact](stacks:005A) open with a [compactification](@definition-compactification-refinement)
$V\subseteq Y$ over $S$. There are a $V$-[admissible blow-up](@definition-admissible-blow-up) $Y'\to Y$,
an open $V\subseteq V'\subseteq Y'$ and a [proper](stacks:01W1) map
$\psi:V'\to M$ with $\psi^{-1}(V)=V$ and $\psi|_V=\mathrm{id}_V$.
