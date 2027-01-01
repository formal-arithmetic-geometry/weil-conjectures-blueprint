+++
kind = "proof"
of = "proposition-smooth-proper-curves-torsion-prime"
order = 1580
uses = ["lemma-acyclic-resolutions", "theorem-cohomology-curves", "lemma-finiteness-small-etale-topoi", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open", "theorem-riemann-roch-coherent-serre-duality", "corollary-serre-duality-field-extension", "corollary-degree-jacobian", "corollary-torsion-jacobian-field-extension", "lemma-cohomology-multiplicative-group", "proposition-p-torsion-smooth-proper-curve"]
+++
Pulling back the Kummer sequence of $C_{\acute{e}t}$ by [$\nu_C^*$](@proposition-comparison-morphism-inverse-image), we get
the exact sequence of sheaves on [$C_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site)

$$
0\longrightarrow\mu_n\longrightarrow\nu_C^*\mathbf G_m
\xrightarrow{(\cdot)^n}\nu_C^*\mathbf G_m
\longrightarrow0.
$$

Here surjectivity of the $n$th power map is a local question. For a
unit $a$ the equation $T^n=a$ defines an [étale](stacks:02GI) cover, since its
derivative $nT^{n-1}$ is a unit. Moreover, the global units on the [proper](stacks:01W1) [connected](stacks:004S) curve form the group $k^\times$, which is
$n$-divisible because $k$ is [algebraically closed](stacks:09GQ). Hence the long exact
sequence starts with $H^0(C,\mu_n)=\mu_n(k)$. Since the map
$H^0(C,\mathbf G_m)\to H^0(C,\mathbf G_m)$ is onto, $H^1(C,\mu_n)$
injects into $H^1(C,\mathbf G_m)$. Using
Lemma [lemma-cohomology-multiplicative-group], we read off from the
long exact sequence that

$$
H^1(C,\mu_n)=\operatorname{Pic}(C)[n],\qquad
H^2(C,\mu_n)=\operatorname{Pic}(C)/n,
$$

with all higher groups zero.

Corollary [corollary-degree-jacobian] gives the exact sequence

$$
0\longrightarrow J(C)(k)\longrightarrow\operatorname{Pic}(C)
\xrightarrow{\deg}\mathbf Z\longrightarrow0.
$$

Multiplication by $n$ on [$J(C)(k)$](@theorem-picard-scheme-jacobian-over-separably) is surjective, with kernel
[$J(C)[n](k)$](@theorem-picard-scheme-jacobian-over-separably), and [$J(C)[n]$](@theorem-picard-scheme-jacobian-over-separably) is [finite](stacks:01WH) [étale](stacks:02GI) of rank $n^{2g}$
(Corollary [corollary-torsion-jacobian-field-extension]).  Applying the snake lemma to
multiplication by $n$ on this sequence, and using that $\mathbf Z$ is
torsion free, we obtain $\operatorname{Pic}(C)[n]=J(C)[n](k)$ and
$\operatorname{Pic}(C)/n=\mathbf Z/n$ via the degree. In particular,
$H^1(C,\mu_n)$ is noncanonically isomorphic to $(\mathbf Z/n)^{2g}$
[Stacks, [03RQ](https://stacks.math.columbia.edu/tag/03RQ)].

Under an [algebraically closed](stacks:09GQ) extension $k'/k$, the [schemes](stacks:01IJ) [$J(C)$](@theorem-picard-scheme-jacobian-over-separably) and [$J(C)[n]$](@theorem-picard-scheme-jacobian-over-separably)
base change to the corresponding objects for $C_{k'}$. The map
$J(C)[n](k)\to J(C)[n](k')$ is bijective by
Corollary [corollary-torsion-jacobian-field-extension]. The same argument
applies to the [finite](stacks:01WH) [étale](stacks:02GI) [scheme](stacks:01IJ) $\mu_n$. Finally, pullback of [line
bundles](stacks:01CS) preserves the degree. Hence the pullback maps on cohomology are
isomorphisms.
