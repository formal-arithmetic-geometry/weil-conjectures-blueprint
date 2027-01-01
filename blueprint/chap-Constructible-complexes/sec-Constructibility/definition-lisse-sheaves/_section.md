+++
id = "definition-lisse-sheaves"
kind = "definition"
title = "Lisse sheaves"
order = 221
lean = ["AlgebraicGeometry.ProEtale.IsLisseComplex"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "definition-constructible-sheaves"]
+++
Let $\Lambda$ be a commutative condensed ring. A $\Lambda_X$-module $M$ is
*lisse* if it satisfies the condition of
Definition [definition-constructible-sheaves](1) on $X$ itself, without
a [stratification](stacks:09Y1). A complex $K\in D(X_{\mathrm{pro}\acute{e}t},\Lambda)$ is *lisse*
if its cohomology sheaves are lisse.
