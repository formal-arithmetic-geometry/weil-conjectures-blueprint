+++
id = "lemma-weil-sheaves-point-mixed"
kind = "lemma"
title = "Weil sheaves on a point are mixed"
order = 1060
lean = ["AlgebraicGeometry.WeilSheaf.isMixed_of_locallyQuasiFinite", "AlgebraicGeometry.FieldWeilSheaf.isMixed_toWeilSheaf_transition_of_locallyQuasiFinite"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "definition-weights"]
+++
Every [constructible](@definition-constructible-sheaves) [Weil $\overline{\mathbf Q}_\ell$-sheaf](@definition-weil-structure) on $\operatorname{Spec}k_0$ is
[mixed](@definition-weights). A [constructible](@definition-constructible-sheaves) [Weil $E$-sheaf](@definition-weil-structure) on $\operatorname{Spec}k_0$
becomes [mixed](@definition-weights) after extending scalars to a finite extension of $E$
containing the eigenvalues of Frobenius.
