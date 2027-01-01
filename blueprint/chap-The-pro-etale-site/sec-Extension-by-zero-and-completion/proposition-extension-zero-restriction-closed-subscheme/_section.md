+++
id = "proposition-extension-zero-restriction-closed-subscheme"
kind = "proposition"
title = "Extension by zero and restriction to a closed subscheme"
order = 201
lean = ["AlgebraicGeometry.ProEtale.RingSheaf.preservesLimitsOfSize_upperStar_of_isCompl", "AlgebraicGeometry.ProEtale.RingSheaf.preservesColimitsOfSize_upperStar", "AlgebraicGeometry.ProEtale.RingSheaf.preservesFiniteColimits_lowerStar_of_isCompl", "AlgebraicGeometry.ProEtale.RingSheaf.fullyFaithfulLowerStar", "AlgebraicGeometry.ProEtale.RingSheaf.preservesFiniteLimits_openImmersionLowerShriek", "AlgebraicGeometry.ProEtale.RingSheaf.preservesFiniteColimits_openImmersionLowerShriek", "AlgebraicGeometry.ProEtale.RingSheaf.shortExact_openClosedShortComplex", "AlgebraicGeometry.ProEtale.RingSheaf.preservesLimitsOfShape_discrete_openImmersionLowerShriek", "AlgebraicGeometry.ProEtale.RingSheaf.isHomotopyLimit_mapCone_openImmersionLowerShriek", "AlgebraicGeometry.ProEtale.RingSheaf.isIso_openImmersionLowerShriekBaseChangeHom"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality"]
+++
Let $X$ be [quasi-compact](stacks:005A) and [quasi-separated](stacks:01KK), $j:U\hookrightarrow X$
a [quasi-compact](stacks:01K3) [open immersion](stacks:01IO), and $i:Z\hookrightarrow X$ its
closed complement. For a sheaf of rings $\mathcal R$ on [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site), we use its
inverse images as the coefficient rings on $U$ and $Z$. Thus
$i^*$ goes from $\mathcal R$-module sheaves on [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site) to $i^*\mathcal R$-module
sheaves on [$Z_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site), $i_*$ goes back, and $j^*$, $j_!$ relate
$\mathcal R$-module sheaves on [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site) and $j^*\mathcal R$-module sheaves on
[$U_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site).
Then $i^*$ is exact and preserves all small limits and colimits;
$i_*$ is exact and fully faithful. The functors $j^*$ and $j_!$ are
exact, and every $\mathcal R$-module sheaf $M$ has the exact sequence

$$
0\longrightarrow j_!j^*M\longrightarrow M
\longrightarrow i_*i^*M\longrightarrow0.
$$

Moreover $j_!$ preserves products and derived inverse limits of
module complexes. Finally, for a morphism $g:X'\to X$ with base changes
$j':U'\hookrightarrow X'$ and $g':U'\to U$, the canonical map
$j'_!g'^*\to g^*j_!$ is an isomorphism.
