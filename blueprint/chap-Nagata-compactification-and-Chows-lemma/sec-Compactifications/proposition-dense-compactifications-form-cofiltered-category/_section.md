+++
id = "proposition-dense-compactifications-form-cofiltered-category"
kind = "proposition"
title = "Dense compactifications form a cofiltered category"
order = 1419
lean = ["AlgebraicGeometry.Compactification.exists_isDense_isStrict_refinement", "AlgebraicGeometry.Compactification.refinement_morphisms", "AlgebraicGeometry.Compactification.DenseCategory.isCofiltered_and_isThin"]
uses = ["definition-compactification-refinement"]
+++
Let $S$ be [quasi-compact](stacks:005A) and [quasi-separated](stacks:01KK), and let $f:X\to S$ be [separated](stacks:01KK)
and [of finite type](stacks:01T1). Any finite family of [dense compactifications](@definition-compactification-refinement) of $f$ has a
[common dense refinement](@definition-compactification-refinement). Morphisms between [dense compactifications](@definition-compactification-refinement) that
restrict to the identity on $X$ are unique, [proper](stacks:01W1), and automatically satisfy
$h^{-1}(X)=X$. The category of [dense compactifications](@definition-compactification-refinement) of $f$ is therefore
cofiltered.
