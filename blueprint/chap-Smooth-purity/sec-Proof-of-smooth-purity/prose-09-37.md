+++
id = "prose-09-37"
kind = "hidden"
title = "Proof of smooth purity (3)"
order = 820
+++
As a check, take $X=\mathbf A^1_k$ with $k$ [algebraically closed](stacks:09GQ). The
adjunction gives
$\Hom(R\Gamma_c(\mathbf A^1,\Lambda),\Lambda[-2])\simeq\Hom(\Lambda_X,a^!\Lambda[-2])
=H^0(\mathbf A^1,\Lambda(1))=\Lambda(1)$, and indeed
$R\Gamma_c(\mathbf A^1,\Lambda)=\Lambda(-1)[-2]$.

If $k$ is [algebraically closed](stacks:09GQ), taking global sections turns the trace
[$\operatorname{Tr}_a(\Lambda_{\operatorname{Spec}k})$](@definition-trace-map) into a map
$R\Gamma_c(X_{\mathrm{pro}\acute{e}t},\Lambda_X(d))[2d]\to\Lambda$, and taking $H^0$ of
it gives the trace map
$H_c^{2d}(X_{\mathrm{pro}\acute{e}t},\Lambda_X(d))\to\Lambda$.
For example, for $X=\mathbf P^1_k$ it sends $c_1(\mathcal O(1))$ to $1$.
