+++
kind = "proof"
of = "lemma-extension-separably-closed-ground-field"
order = 365
uses = ["theorem-cohomology-curves"]
+++
A [purely inseparable](stacks:09HE) extension does not change the étale [topos](stacks:00XA), which
allows us to replace $k$ and $k'$ by their [algebraic closures](stacks:09GS) and then
apply $(C_7)$.

By the classical
comparison we may compute on the [étale site](stacks:021B). Choose compatible
[algebraic closures](stacks:09GS) $\bar k\subseteq\bar k'$. Since $\bar k/k$ and
$\bar k'/k'$ are [purely inseparable](stacks:09HE), $C_{\bar k}\to C$ and
$C_{\bar k'}\to C_{k'}$ are [universal homeomorphisms](stacks:04DD), and hence they induce
equivalences of small étale [topoi](stacks:00XA) [Stacks, [03SI](https://stacks.math.columbia.edu/tag/03SI)]. This reduces the
claim to the pullback from $C_{\bar k}$ to $C_{\bar k'}$, which is an
isomorphism by $(C_7)$ of Theorem [theorem-cohomology-curves]. Since all these maps are
pullback maps, the comparison square commutes [Stacks, [0A5E](https://stacks.math.columbia.edu/tag/0A5E)].
