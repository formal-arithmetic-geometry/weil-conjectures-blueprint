+++
id = "proposition-pro-etale-site-separably-closed"
kind = "proposition"
title = "The pro-étale site of a separably closed field"
order = 173
lean = ["AlgebraicGeometry.ProEtale.constantSheafIsoContinuousMapAddSheaf", "AlgebraicGeometry.ProEtale.isEquivalence_upperStarFromPoint", "AlgebraicGeometry.ProEtale.geometric_field_proetale_evaluation"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "lemma-extremally-disconnected-covers"]
+++
Let $\Omega$ be a separably closed field. The category of [pro-étale
affines](@definition-ind-etale-pro-etale-weakly) over $\operatorname{Spec}\Omega$ is equivalent to the category
of [profinite sets](stacks:08ZX), with finite jointly surjective families as covers.
Consequently its [topos](stacks:00XA) is, up to a set-theoretic cutoff, the [topos](stacks:00XA) of condensed sets. A discrete
ring $A$ defines the classical [constant sheaf](stacks:093Q), while a profinite
or locally profinite coefficient ring defines its sheaf of continuous
functions on [profinite sets](stacks:08ZX).
