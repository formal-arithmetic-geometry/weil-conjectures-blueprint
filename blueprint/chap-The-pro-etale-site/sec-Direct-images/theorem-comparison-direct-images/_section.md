+++
id = "theorem-comparison-direct-images"
kind = "theorem"
title = "Comparison of direct images"
order = 133
lean = ["AlgebraicGeometry.ProEtale.rightDerivedLowerStarComparisonPlusBaseChange", "AlgebraicGeometry.ProEtale.rightDerivedLowerStarComparisonPlusIso", "AlgebraicGeometry.ProEtale.isIso_rightDerivedLowerStarComparisonPlusBaseChange"]
uses = ["definition-small-pro-etale-site", "proposition-topos-functoriality", "proposition-comparison-morphism-inverse-image"]
+++
If $g$ is [quasi-compact](stacks:01K3) and [quasi-separated](stacks:01KK), the canonical natural
transformation

$$
\nu_Y^*Rg_{\acute{e}t,*}K\longrightarrow
Rg_{\mathrm{pro}\acute{e}t,*}\nu_X^*K
\tag{2.9}
$$

is an isomorphism for $K\in D^+(X_{\acute{e}t},\Lambda)$.
