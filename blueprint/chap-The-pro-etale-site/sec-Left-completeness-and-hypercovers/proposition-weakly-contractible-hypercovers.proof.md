+++
kind = "proof"
of = "proposition-weakly-contractible-hypercovers"
order = 104
uses = ["proposition-etale-implications", "lemma-stability", "proposition-pro-etale-coverings", "proposition-w-local-components", "proposition-splitting-ind-etale-covers", "theorem-existence-contractible-covers", "theorem-pro-etale-refinements-weakly-etale", "lemma-w-contractible-affines-projective", "definition-weak-contractibility"]
+++
We build a hypercover whose terms have no higher cohomology, so that
the hypercover spectral sequence collapses to the complex of sections.
By quasi-compactness each term can be taken to be a single [affine](stacks:01HW).

We start with a [weakly contractible](@definition-weak-contractibility) cover of $U$, and at each stage we cover
the matching object by [weakly contractible](@definition-weak-contractibility) affines, as for [fibre
products](stacks:01JP) above. The matching objects are
finite limits of [quasi-compact](stacks:005A), [quasi-separated](stacks:01KK) [schemes](stacks:01IJ), so they are again
[quasi-compact](stacks:005A) and [quasi-separated](stacks:01KK) and are covered by finitely many [affine](stacks:01HW)
[weakly contractible](@definition-weak-contractibility) objects. Taking finite disjoint unions, we get a single [affine](stacks:01HW)
term in each degree; see [Stacks, [09A1](https://stacks.math.columbia.edu/tag/09A1)].

For a sheaf $M$, the hypercover spectral sequence has
$E_1^{r,s}=H^s(W_r,M)$, and the rows with $s>0$ vanish by
Corollary [corollary-evaluation-weakly-contractible-objects](1). The remaining row is the
cosimplicial complex of sections. For bounded-below $K^\bullet$, choose
a bounded-below injective resolution $K^\bullet\to I^\bullet$. Since
evaluation on $W_r$ is exact, $K^\bullet(W_r)\to I^\bullet(W_r)$ is a
[quasi-isomorphism](stacks:0115). After a shift, both double complexes lie in the
first quadrant, so their total complexes are quasi-isomorphic, and
hypercover descent for $I^\bullet$ identifies the second with
$R\Gamma(U,K)$. See [Stacks, [09A2](https://stacks.math.columbia.edu/tag/09A2)].
