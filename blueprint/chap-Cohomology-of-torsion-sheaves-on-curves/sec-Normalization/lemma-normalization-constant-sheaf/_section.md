+++
id = "lemma-normalization-constant-sheaf"
kind = "lemma"
title = "Normalization of a constant sheaf"
order = 1605
lean = ["AlgebraicGeometry.exists_mono_lowerShriek_constantModSheaf_lowerStar", "AlgebraicGeometry.Etale.exists_upperStar_constantSheafToLowerStar_iso"]
+++
Let $C$ be a reduced curve of finite type over an algebraically closed
field, and let $\pi:C^{\mathrm{nor}}\to C$ be its normalization.  For a
finite abelian group $M$, the natural map

$$
\underline M_C\longrightarrow \pi_*\underline M_{C^{\mathrm{nor}}}
$$

is injective with cokernel supported on finitely many points.  At a
point with $b$ geometric branches, the cokernel is $M^b/\Delta M$, where $\Delta$ is the diagonal.
These cokernels and the resulting exact sequences commute with
algebraically closed field extension.
