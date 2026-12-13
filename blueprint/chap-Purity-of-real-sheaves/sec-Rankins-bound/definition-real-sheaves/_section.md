+++
id = "definition-real-sheaves"
kind = "definition"
title = "Real sheaves"
order = 1156
lean = ["AlgebraicGeometry.WeilGroup.IsReal", "AlgebraicGeometry.WeilGroup.IsReal.map_conj_localEigenvalues", "AlgebraicGeometry.WeilGroup.isReal_of_map_conj_localEigenvalues", "AlgebraicGeometry.WeilSheaf.IsReal", "AlgebraicGeometry.WeilGroup.IsReal.conj_sum_map_pow_localEigenvalues", "AlgebraicGeometry.WeilSheaf.IsReal.conj_map_trace_frobeniusEnd_pow"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "lemma-perfect-complexes-geometric-point", "lemma-logarithm-determinant"]
+++
A [Weil sheaf](@definition-weil-structure) $\mathcal G$ is $\iota$-real if
$\iota\det(1-T\operatorname{Frob}_x\mid\mathcal G_{\bar x})$ has real coefficients for
every closed point; equivalently, the multiset of its complex
eigenvalues at each point is stable under complex conjugation.  In
particular, the traces of all positive powers of [local Frobenius](@theorem-trace-formula-euler-product) are
real.
