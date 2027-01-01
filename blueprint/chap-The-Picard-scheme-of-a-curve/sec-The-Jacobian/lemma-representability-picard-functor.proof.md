+++
kind = "proof"
of = "lemma-representability-picard-functor"
order = 1548
uses = ["definition-small-pro-etale-site", "lemma-acyclic-resolutions", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open", "lemma-rigidification-along-section", "theorem-riemann-roch-coherent-serre-duality", "lemma-coherent-base-change-invertible-sheaves", "proposition-divisors-degree-g-open-chart", "lemma-twisting-h-0-1-h"]
+++
The preceding lemmas assume $C$ geometrically integral. To see that this
holds, note that $\bar k/k$ is [purely inseparable](stacks:09HE). Hence $C_{\bar k}\to C$
is a homeomorphism, and $C_{\bar k}$ is [connected](stacks:004S) and [smooth](stacks:01V5), hence
[integral](stacks:01OK). We rigidify using a point $P\in C(k)$. Such a point exists
because $k$ is separably closed and the $k$-points of the [smooth](stacks:01V5) curve
$C$ are dense [Stacks, [056U](https://stacks.math.columbia.edu/tag/056U)].

By Proposition [proposition-divisors-degree-g-open-chart] we have a
representable open subfunctor $F\subset\operatorname{Pic}_{C/k}$. For a fixed class
$M\in\operatorname{Pic}_{C/k}(k)$, the translate
$M^{-1}F$, consisting of the classes $\mathcal L$ with
$\mathcal L\otimes M$ in $F$, is another representable open
subfunctor.

We show that these translates cover [$\operatorname{Pic}_{C/k}$](@definition-relative-picard-functor). Let a
class on a $k$-[scheme](stacks:01IJ) $T$ and a point $t\in T$ be given. We apply
Lemma [lemma-twisting-h-0-1-h] to its fibre over the [residue field](stacks:07BI)
$k'=\kappa(t)$. This gives an [invertible sheaf](stacks:01CS) $\mathcal M_0$ on $C$,
defined over $k$, such that the twisted fibre has $h^0=1$ and $H^1=0$.
By Lemma [lemma-coherent-base-change-invertible-sheaves], the twisted class then
lies in $F$ over an open neighbourhood of $t$. Letting $t$ vary, we see
that the open loci where the corresponding translated class lies
in $F$ cover $T$. Note that the translates are indexed by classes over
$k$, while the points of $T$ have arbitrary [residue fields](stacks:07BI). This is why
Lemma [lemma-twisting-h-0-1-h] asks for a twist defined over $k$ for
every extension $k'$.

The intersections of the charts are open in either chart, and their
transition isomorphisms satisfy the cocycle condition by functoriality.
An fppf sheaf covered by representable open subfunctors is
representable [Stacks, [0B9Q](https://stacks.math.columbia.edu/tag/0B9Q), [0B9Z](https://stacks.math.columbia.edu/tag/0B9Z)]. Hence gluing the charts gives a
[scheme](stacks:01IJ) representing [$\operatorname{Pic}_{C/k}$](@definition-relative-picard-functor). It is [locally of finite
type](stacks:01T1) because each chart is an open of $\operatorname{Hilb}^{g}_{C/k}$.
