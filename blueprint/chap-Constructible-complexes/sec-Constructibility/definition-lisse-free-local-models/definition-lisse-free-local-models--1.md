+++
id = "definition-lisse-free-local-models--1"
kind = "definition"
title = "Lisse sheaves with free local models (1)"
name_showing = false
order = 224501
lean = ["AlgebraicGeometry.ProEtale.IsLisseCoefficientModule"]
uses = ["definition-ind-etale-pro-etale-weakly--3", "lemma-stability--1", "lemma-stability--2", "lemma-stability--5", "definition-small-pro-etale-site--1", "proposition-topos-functoriality--2", "example-locally-constant-functions-w-local--1", "corollary-finite-quotients-their-transition-maps--3", "lemma-inverse-image-coefficient-sheaves--1"]
+++
Let $\Lambda$ be a commutative condensed ring. A $\Lambda_X$-module $M$ is
*lisse with free local models* if there is a pro-étale cover $\{U_i\to X\}$ such
that each $M|_{U_i}$ is free of finite rank, $M|_{U_i}\simeq\Lambda_{U_i}^{n_i}$; the
ranks $n_i$ may vary with $i$.
