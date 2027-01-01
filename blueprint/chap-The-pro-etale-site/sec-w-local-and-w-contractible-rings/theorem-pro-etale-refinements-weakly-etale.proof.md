+++
kind = "proof"
of = "theorem-pro-etale-refinements-weakly-etale"
order = 63
uses = ["proposition-etale-implications", "lemma-stability", "definition-w-local-w-strictly-local", "proposition-w-local-components", "example-locally-constant-functions-w-local"]
+++
[Weakly étale](@definition-ind-etale-pro-etale-weakly) and [ind-étale](@definition-ind-etale-pro-etale-weakly) maps differ only in
how [local rings](stacks:07BI) are glued. Namely, after strict localization of the base a
[weakly étale](@definition-ind-etale-pro-etale-weakly) map identifies [local rings](stacks:07BI), that is, for every prime $\mathfrak q$ of $B$ lying over
$\mathfrak p\subset R$ the induced map of [local rings](stacks:07BI) $R_{\mathfrak p}\to B_{\mathfrak q}$ is an isomorphism.
Such a map becomes [ind-Zariski](stacks:096N) after refinement.

Applying the construction of simultaneous strict localizations to the pair
$R\to B$ we obtain compatible [ind-étale](@definition-ind-etale-pro-etale-weakly) refinements $R\to C$
and $B\to D$, with both spectra [w-local](@definition-w-local-w-strictly-local) and with closed points of
$D$ mapping to closed points of $C$. The map $C\to D$ is still [weakly
étale](@definition-ind-etale-pro-etale-weakly) by Lemma [lemma-stability], and the [local rings](stacks:07BI)
of $C$ at closed points are [strictly henselian](stacks:04GF). Olivier's rigidity
theorem says that a [weakly étale](@definition-ind-etale-pro-etale-weakly) local map out of a [strictly
henselian](stacks:04GF) [local ring](stacks:07BI) is an isomorphism; see [Stacks, [092Z](https://stacks.math.columbia.edu/tag/092Z)]. Applying it at
the closed points of $D$, which lie over closed points of $C$, we get
isomorphisms of [local rings](stacks:07BI) there. Every point of the [w-local](@definition-w-local-w-strictly-local)
$\operatorname{Spec}(D)$ is a generalization of a closed point, and its
[local ring](stacks:07BI) is a localization of the [local ring](stacks:07BI) at that closed point.
Hence $C\to D$ identifies all [local rings](stacks:07BI). For a ring map that identifies
[local rings](stacks:07BI) there is a [faithfully flat](stacks:00HB) [ind-Zariski](stacks:096N) refinement of the target
over which the map becomes [ind-Zariski](stacks:096N) [Stacks, [097G](https://stacks.math.columbia.edu/tag/097G)]. Applied to $C\to D$,
this gives a [faithfully flat](stacks:00HB) [ind-Zariski](stacks:096N) map $D\to D'$ such that
$C\to D'$ is [ind-Zariski](stacks:096N), and we take $B'=D'$.

The algebra $B'$ has the two required properties. The map $B\to B'$ is the
composite $B\to D\to D'$ of two [faithfully flat](stacks:00HB) [ind-étale](@definition-ind-etale-pro-etale-weakly) maps, and
$R\to B'$ is the composite $R\to C\to D'$ of an [ind-étale](@definition-ind-etale-pro-etale-weakly) and an
[ind-Zariski](stacks:096N) map. Both composites are [ind-étale](@definition-ind-etale-pro-etale-weakly) by
Lemma [lemma-stability]. For details see [Stacks, [097Z](https://stacks.math.columbia.edu/tag/097Z)].
