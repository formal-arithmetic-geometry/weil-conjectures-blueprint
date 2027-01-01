+++
kind = "proof"
of = "lemma-pbc-projective-space"
order = 396
uses = ["definition-derived-base-change-map", "definition-torsion-sheaves", "lemma-finite-morphisms", "lemma-composition-cancellation", "lemma-finite-cover-projective-space"]
+++
The case $n=0$ is the identity. For $n\geq1$, the projection
$(\mathbf P^1_S)^n\to S$ is a composite of $n$ projections of projective
lines over successive bases. Hence it satisfies [$\mathrm{PBC}_\Lambda$](@definition-torsion-pbc-property) by the
hypothesis and Lemma [lemma-composition-cancellation](i). The [finite](stacks:01WH)
surjection $\sigma_n$ of Lemma [lemma-finite-cover-projective-space]
is a morphism over $S$, and it satisfies [$\mathrm{PBC}_\Lambda$](@definition-torsion-pbc-property) by
Lemma [lemma-finite-morphisms]. Cancelling $\sigma_n$ by
Lemma [lemma-composition-cancellation](ii), we obtain
[$\mathrm{PBC}_\Lambda$](@definition-torsion-pbc-property) for $\mathbf P^n_S\to S$.
