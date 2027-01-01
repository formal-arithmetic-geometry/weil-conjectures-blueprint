+++
id = "lemma-functoriality-deformation"
kind = "lemma"
title = "Functoriality of the deformation"
order = 1632
lean = ["AlgebraicGeometry.Scheme.IdealSheafData.deformationSpaceMap", "AlgebraicGeometry.Scheme.IdealSheafData.isClosedImmersion_deformationSpaceToPullback", "AlgebraicGeometry.Scheme.IdealSheafData.isIso_deformationSpaceToPullback_of_flat", "AlgebraicGeometry.ProEtale.CondensedRing.isPullback_zeroSectionSpecialFibreMap", "AlgebraicGeometry.ProEtale.CondensedRing.isProper_deformationTotalMap", "AlgebraicGeometry.ProEtale.CondensedRing.smooth_deformationTotalMap", "AlgebraicGeometry.ProEtale.CondensedRing.deformationTotalMap"]
uses = ["definition-deformation-normal-bundle"]
+++
Let $f:X'\to X$ be a morphism of [separated](stacks:01KK) $k$-[schemes](stacks:01IJ) [of finite type](stacks:01T1),
let $Z'\subset X'$ be a [closed subscheme](stacks:01IO) with ideal $I'$, and suppose
that $f^{-1}(I)\mathcal O_{X'}\subset I'$.  Then $f$ induces
$\widetilde f:\mathcal D_{Z'}X'\to\mathcal D_ZX$.
If $Z'=f^{-1}Z$ schematically, then

$$
\mathcal D_{Z'}X'\longrightarrow X'\times_X\mathcal D_ZX
$$

is a [closed immersion](stacks:01IO), and it is an isomorphism if $f$ is [flat](stacks:01U3).
Moreover, $\widetilde f_s^{-1}(Z)=Z'$ schematically.
In this case $\widetilde f$ is [proper](stacks:01W1) when $f$ is [proper](stacks:01W1) and [smooth](stacks:01V5)
when $f$ is [smooth](stacks:01V5).
