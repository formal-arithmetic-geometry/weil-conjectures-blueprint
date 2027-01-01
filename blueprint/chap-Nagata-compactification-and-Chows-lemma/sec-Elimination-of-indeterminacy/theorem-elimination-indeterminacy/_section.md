+++
id = "theorem-elimination-indeterminacy"
kind = "theorem"
title = "Elimination of indeterminacy"
order = 1446
lean = ["AlgebraicGeometry.exists_admissibleBlowup_isOpenImmersion_strictTransformMap"]
uses = ["definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "definition-admissible-blow-up", "lemma-making-open-schematically-dense", "definition-strict-transform", "lemma-products-composites-u-admissible-blow", "theorem-extension-partial-section"]
+++
Let $T$ be qcqs, let $U\subseteq T$ be a [quasi-compact](stacks:005A) open, and let
$W\to T$ be [separated](stacks:01KK) and [of finite type](stacks:01T1), with $W_U\to U$ an
isomorphism. There is a $U$-[admissible blow-up](@definition-admissible-blow-up) $T'\to T$ such that
the inverse image of $U$ is [schematically dense](stacks:01RB) in $T'$ and the [strict
transform](@definition-strict-transform) $W'\to T'$ of $W\to T$ is an [open immersion](stacks:01IO).
