+++
id = "definition-trace-map-affine-line--1"
kind = "definition"
title = "Trace map of the affine line (1)"
name_showing = false
order = 729001
aliases = ["bp-r219-1"]
lean = ["AlgebraicGeometry.Etale.affineLineTrace", "AlgebraicGeometry.ProEtale.CondensedRing.PadicIntegersRingObj.affineLineTrace", "AlgebraicGeometry.ProEtale.CondensedRing.ContinuousMapRingObj.affineLineTrace", "AlgebraicGeometry.ProEtale.CondensedRing.affineLineTrace"]
+++
The *trace map of the affine line* is the composite

$$
\operatorname{Tr}_p:Rp_!\Lambda_{\mathbf A^1_Y}(1)[2]
\simeq Rq_*j_!\Lambda_{\mathbf A^1_Y}(1)[2]
\longrightarrow Rq_*\Lambda_{\mathbf P^1_Y}(1)[2]
\xrightarrow{\ \operatorname{Tr}_q\ }\Lambda_Y,
\tag{9.1}
$$

where the first arrow is induced by the counit $j_!j^*\to\mathrm{id}$ and
$\operatorname{Tr}_q$ is the trace map of the projective line: for finite
$\Lambda$ it is the map (6.5) of
Lemma [lemma-cohomology-projective-line-trace] for the projection $q$, and
otherwise it is the trace of
Proposition [proposition-ell-adic-cycle-class-diagonal].
