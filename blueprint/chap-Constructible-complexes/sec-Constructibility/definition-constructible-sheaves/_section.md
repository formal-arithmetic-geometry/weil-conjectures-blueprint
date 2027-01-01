+++
id = "definition-constructible-sheaves"
kind = "definition"
title = "Constructible sheaves"
order = 219
lean = ["AlgebraicGeometry.ProEtale.HasFiniteConstantLocalModel", "AlgebraicGeometry.ProEtale.HasFiniteConstantLocalModelOnCover", "AlgebraicGeometry.ProEtale.finiteConstantLocalModelOnCover_iff_scalarMatrix", "AlgebraicGeometry.ProEtale.finiteConstantLocalModel_iff_exists_cover", "AlgebraicGeometry.ProEtale.IsConstantModelConstructible", "AlgebraicGeometry.ProEtale.IsFiniteConstantStratified", "AlgebraicGeometry.ProEtale.ConstantModelConstructible", "AlgebraicGeometry.ProEtale.ConstantModelBoundedConstructible", "AlgebraicGeometry.ProEtale.constantModelBoundedConstructible", "DerivedCategory.torAmplitudeIn", "AlgebraicGeometry.ProEtale.ConstantModelConstructibleFiniteTor", "DerivedCategory.finiteTorAmplitude"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "lemma-extremally-disconnected-covers", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves"]
+++
Let $\Lambda$ be a commutative condensed ring.

1. Consider the following condition on a $\Lambda_X$-module $M$:
   there is a [pro-étale cover](@definition-small-pro-etale-site) $\{U_i\to X\}$ and finitely presented
   modules $P_i$ over the ring $\Lambda(*)$ of sections over the point such that
   $$
   M|_{U_i}\simeq\Lambda_{U_i}\otimes_{\Lambda(*)}P_i.
   $$
   Here $\Lambda(*)$ and $P_i$ are [constant sheaves](stacks:093Q) on $U_i$, acting
   through $\Lambda(*)\to\Lambda_{U_i}$. Equivalently, on each $U_i$ the
   module $M$ has a presentation by a finite matrix with entries in
   $\Lambda(*)$.
2. For qcqs $X$, a $\Lambda_X$-module $M$ is *constructible* if
   there is a finite [stratification](stacks:09Y1) of $X$ by constructible [locally
   closed subschemes](stacks:01IO) such that on each stratum $S$ the restriction
   $M|_S$ satisfies the condition of (1). On an arbitrary [scheme](stacks:01IJ) this condition is
   imposed locally on [affine](stacks:01HW) opens.

We write $\Cons(X,\Lambda)\subset\operatorname{Mod}(X_{\mathrm{pro}\acute{e}t},\Lambda)$ for the full
subcategory of constructible sheaves, and $\Dbc(X,\Lambda)\subset
D(X_{\mathrm{pro}\acute{e}t},\Lambda)$ for the full subcategory of bounded complexes with
constructible cohomology sheaves. A complex $K$ has *Tor amplitude
in $[a,b]$* if $K\otimes^{\mathbf L}_{\Lambda_X}N$ has cohomology only
in $[a,b]$ for every sheaf $N$ of $\Lambda_X$-modules. We write
$D^b_{\mathrm{ctf}}(X,\Lambda)$ for the full subcategory of $\Dbc(X,\Lambda)$ of
complexes of finite Tor amplitude.
