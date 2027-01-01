+++
id = "theorem-comparison-constructible-sheaves"
kind = "theorem"
title = "Comparison for constructible sheaves"
order = 149
lean = ["AlgebraicGeometry.ProEtale.constructibleComparison"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "definition-classical-pro-etale-sheaves", "proposition-comparison-morphism-inverse-image"]
+++
Let $X$ be [quasi-compact](stacks:005A) and [quasi-separated](stacks:01KK). For a discrete
Noetherian $\Lambda$, every constructible
pro-étale $\Lambda_X$-module sheaf is [classical](@definition-classical-pro-etale-sheaves). The functor
[$\nu_X^*$](@proposition-comparison-morphism-inverse-image) gives an equivalence from constructible étale sheaves of
$\Lambda$-modules to $\Cons(X,\Lambda)$, and an equivalence
$D^b_c(X_{\acute{e}t},\Lambda)\to\Dbc(X,\Lambda)$ of bounded constructible
[derived categories](stacks:05RU).
