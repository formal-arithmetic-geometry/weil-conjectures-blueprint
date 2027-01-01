+++
id = "theorem-smooth-base-change-classical-torsion-2"
kind = "theorem"
title = "Smooth base change for classical torsion complexes"
order = 694
lean = ["AlgebraicGeometry.ProEtale.isIso_derivedBaseChangeMap_app_of_smooth_of_torsion", "AlgebraicGeometry.Etale.isIso_baseChange_app_of_smooth_of_isTorsionSheafOfInvertibleOrder", "AlgebraicGeometry.Etale.isIso_baseChange_app_of_smooth"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "proposition-comparison-morphism-inverse-image", "definition-derived-base-change-map", "definition-pro-etale-base-change-map"]
+++
In (8.1), let $g$ be [smooth](stacks:01V5) and $f$ [quasi-compact](stacks:01K3) and
[quasi-separated](stacks:01KK). Let $\Lambda$ be a discrete commutative ring
annihilated by an integer $n$ invertible on $Y$. For every

$$
K\in D^+_{\mathrm{class}}(X_{\mathrm{pro}\acute{e}t},\Lambda)
$$

the canonical map (4.5) is an isomorphism.
