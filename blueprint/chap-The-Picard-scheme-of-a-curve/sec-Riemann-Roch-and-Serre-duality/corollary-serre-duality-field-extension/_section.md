+++
id = "corollary-serre-duality-field-extension"
kind = "corollary"
title = "Serre duality and field extension"
order = 1530
lean = ["AlgebraicGeometry.Scheme.IsSerreDualityTrace.baseChange", "AlgebraicGeometry.Scheme.arithmeticGenus_pullback"]
+++
Let $k'/k$ be a field extension. Under flat base change for coherent
cohomology and the identification
$\omega_{C_{k'}/k'}\simeq\omega_{C/k}|_{C_{k'}}$, the [Serre duality](@theorem-riemann-roch-coherent-serre-duality)
pairing for $\mathcal L|_{C_{k'}}$ is obtained from that for
$\mathcal L$ by extension of scalars. In particular, the [genus](stacks:0BY7) is
unchanged by field extension.
