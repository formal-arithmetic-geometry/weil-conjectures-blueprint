+++
id = "lemma-extending-isomorphism-over-closure-closed"
kind = "lemma"
title = "Extending an isomorphism over the closure of a closed subset"
order = 1455
lean = ["AlgebraicGeometry.exists_admissibleBlowup_isIso_strictTransformMap_near_closure"]
uses = ["definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "definition-admissible-blow-up", "lemma-making-open-schematically-dense", "definition-strict-transform", "lemma-products-composites-u-admissible-blow", "theorem-extension-partial-section", "theorem-elimination-indeterminacy"]
+++
Let $q:P\to T$ be a [proper](stacks:01W1) morphism of qcqs [schemes](stacks:01IJ), let $V\subseteq T$
be a [quasi-compact](stacks:005A) open, and let $F\subseteq V$ be closed. Suppose that
$q$ is an isomorphism over a neighbourhood of $F$ in $V$.
After a $V$-[admissible blow-up](@definition-admissible-blow-up), the [strict transform](@definition-strict-transform) of $q$ is an
isomorphism over a neighbourhood of the closure of $F$.
