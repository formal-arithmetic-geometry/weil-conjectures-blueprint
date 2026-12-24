+++
id = "proposition-isomorphisms-reduce-finite-coefficients"
kind = "proposition"
title = "Isomorphisms reduce to finite coefficients"
order = 654
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.isIso_of_isIso_etaleReduction_map", "AlgebraicGeometry.ProEtale.isIso_app_of_squareCompatible_extendScalars", "AlgebraicGeometry.ProEtale.isIso_app_of_squareCompatible_constructibleToPadicAlgCl"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "lemma-extremally-disconnected-covers", "proposition-comparison-morphism-inverse-image", "proposition-pro-etale-site-separably-closed", "lemma-constructible-sheaves", "lemma-extension-scalars-preserves-dctf"]
+++
For each admissible $\Lambda$ let
$F_\Lambda,G_\Lambda:D^b_{\mathrm{ctf}}(X,\Lambda)\to D^b_{\mathrm{ctf}}(Y,\Lambda)$ be exact
functors and $\theta_\Lambda:F_\Lambda\to G_\Lambda$ a natural
transformation of exact functors. Assume that for each coefficient map
$\Lambda\to\Lambda'$ of Proposition [proposition-six-operations-change-coefficients] there are
isomorphisms $F_\Lambda(K)\otimes\Lambda'\simeq F_{\Lambda'}(K\otimes\Lambda')$
and $G_\Lambda(K)\otimes\Lambda'\simeq G_{\Lambda'}(K\otimes\Lambda')$ carrying
$\theta_\Lambda(K)\otimes\Lambda'$ to $\theta_{\Lambda'}(K\otimes\Lambda')$. This
holds, by Proposition [proposition-six-operations-change-coefficients], whenever $F$, $G$ and $\theta$ are
built from the six operations, their units and counits and [base change
maps](@definition-pro-etale-base-change-map), covariantly in $K$. If
$\theta_A(K)$ is an isomorphism for every finite ring $A$ and every
$K\in D^b_{\mathrm{ctf}}(X,A)$, then $\theta_\Lambda(K)$ is an isomorphism for every
admissible $\Lambda$ and every $K\in D^b_{\mathrm{ctf}}(X,\Lambda)$.
