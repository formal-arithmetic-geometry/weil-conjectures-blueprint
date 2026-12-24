+++
id = "definition-lisse-free-local-models"
kind = "definition"
title = "Lisse sheaves with free local models"
order = 224.5
lean = ["AlgebraicGeometry.ProEtale.IsLisseCoefficientModule"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves"]
+++
Let $\Lambda$ be a commutative condensed ring. A $\Lambda_X$-module $M$ is
*lisse with free local models* if there is a [pro-étale cover](@definition-small-pro-etale-site) $\{U_i\to X\}$ such
that each $M|_{U_i}$ is free of finite rank, $M|_{U_i}\simeq\Lambda_{U_i}^{n_i}$; the
ranks $n_i$ may vary with $i$. Such a module is [lisse](@definition-lisse-sheaves), with
$P_i=\Lambda(*)^{n_i}$. If $\Lambda(*)$ is a field, as for $\Lambda=E$ and
$\overline{\mathbf Q}_\ell$, every [lisse](@definition-lisse-sheaves) module is of this form
(Remark [remark-constructible-sheaves-coefficient-rings](3)). It is in this form that
lisse sheaves enter the proofs for field coefficients, such as
Lemma [lemma-constructible-sheaves] and
Lemma [lemma-descent-lisse-qbar-sheaves-finite].
