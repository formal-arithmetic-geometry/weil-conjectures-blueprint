+++
id = "proposition-w-local-components"
kind = "proposition"
title = "Connected components of w-local spaces and rings"
name_showing = false
order = 45
lean = ["WLocalSpace.isHomeomorph_connectedComponents_closedPoints", "IsWLocalRing.connectedComponent_eq_range_comap_localization", "IsWStrictlyLocalRing.exists_connectedComponent_eq_range_comap_localization", "IsStrictlyHenselianLocalRing.isWContractibleRing"]
uses = ["definition-w-local-w-strictly-local"]
+++
1. If $T$ is a [w-local](@definition-w-local-w-strictly-local) [spectral space](stacks:08YG), the natural map
   $T^c\to\pi_0(T)$ is a homeomorphism.
2. If $R$ is [w-local](@definition-w-local-w-strictly-local), the component of $\operatorname{Spec}(R)$
   containing a closed point $\mathfrak m$ is the image of
   $\operatorname{Spec}(R_{\mathfrak m})$. In particular, if $R$ is
   [w-strictly local](@definition-w-local-w-strictly-local), every component is the spectrum of a [strictly
   henselian](stacks:04GF) [local ring](stacks:07BI).
3. A [strictly henselian](stacks:04GF) [local ring](stacks:07BI) is [w-contractible](@definition-w-local-w-strictly-local).
