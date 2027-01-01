+++
id = "proposition-unbounded-comparison-finite-coefficients"
kind = "proposition"
title = "Unbounded comparison for finite coefficients"
order = 166
lean = ["AlgebraicGeometry.ProEtale.finiteCoefficientDerivedComparison_fullyFaithful"]
uses = ["definition-ind-etale-pro-etale-weakly", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-comparison-morphism-inverse-image"]
+++
Let $X$ and $Y$ be [of finite type](stacks:01T1) over the base field $k$, let
$A$ be a finite commutative $\ell$-primary ring, and let
$g:X\to Y$ be [of finite type](stacks:01T1). Then
$\nu_X^*:D(X_{\acute{e}t},A)\to D(X_{\mathrm{pro}\acute{e}t},A)$ is fully faithful and
preserves arbitrary direct sums. The map
(2.9), now a natural transformation of
functors $D(X_{\acute{e}t},A)\to D(Y_{\mathrm{pro}\acute{e}t},A)$, is an isomorphism for every
$K\in D(X_{\acute{e}t},A)$.
