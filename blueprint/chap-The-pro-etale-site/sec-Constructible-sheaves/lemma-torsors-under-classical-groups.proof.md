+++
kind = "proof"
of = "lemma-torsors-under-classical-groups"
order = 144
uses = ["proposition-etale-implications", "proposition-topos-functoriality", "proposition-pro-etale-affines-form-basis", "theorem-classical-sheaves-essential-image"]
+++
Write the group as [$\nu_X^*G_0$](@proposition-comparison-morphism-inverse-image). We may work on an [affine](stacks:01HW) open of $X$.
Using Theorem [theorem-pro-etale-refinements-weakly-etale] and finite [affine](stacks:01HW)
refinements, we refine a trivializing covering to a single [faithfully
flat](stacks:0253) [ind-étale](@definition-ind-etale-pro-etale-weakly) [affine](stacks:01HW) $U\to X$, and we write $U=\varprojlim_iU_i$ with
$U_i$ [affine](stacks:01HW) [étale](stacks:02GI) over $X$. A trivialization over $U$ determines a
transition element in [$\nu_X^*G_0(U\times_XU)$](@proposition-comparison-morphism-inverse-image). By continuity for affine
limits it descends to $G_0(U_i\times_XU_i)$ for some $i$, and the cocycle
identity on the triple product holds after enlarging $i$. Since
$U\to X$ is surjective, each $U_i\to X$ is an [étale](stacks:02GI) covering. Gluing the
trivial [torsor](stacks:03AH) along this cocycle, we get an étale [torsor](stacks:03AH) whose
pullback is isomorphic to the given [torsor](stacks:03AH). Hence the given [torsor](stacks:03AH) is
[classical](@definition-classical-pro-etale-sheaves) by Theorem [theorem-classical-sheaves-essential-image], and it is trivialized by
the [étale](stacks:02GI) covering $U_i\to X$. See [Stacks, [099X](https://stacks.math.columbia.edu/tag/099X)].
