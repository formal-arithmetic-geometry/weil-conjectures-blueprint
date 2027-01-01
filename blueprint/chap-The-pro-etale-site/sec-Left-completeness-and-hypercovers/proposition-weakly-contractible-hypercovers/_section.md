+++
id = "proposition-weakly-contractible-hypercovers"
kind = "proposition"
title = "Weakly contractible hypercovers"
order = 103
lean = ["AlgebraicGeometry.exists_proetale_hypercover_single_affine", "AlgebraicGeometry.Scheme.ProEt.hypercover_computes_boundedBelow_complex"]
uses = ["definition-ind-etale-pro-etale-weakly", "definition-small-pro-etale-site", "proposition-topos-functoriality", "definition-w-local-w-strictly-local"]
+++
Let $U$ be a [quasi-compact](stacks:005A), [quasi-separated](stacks:01KK) object of [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site).
There is a hypercover $W_\bullet\to U$ whose term in every simplicial
degree is one [affine](stacks:01HW) [weakly contractible](@definition-weak-contractibility) object. If
$K\in D^+(X_{\mathrm{pro}\acute{e}t},\mathcal R)$ is represented by a complex
$K^\bullet$ vanishing below degree $a$, then

$$
R\Gamma(U,K)
\simeq \operatorname{Tot}\bigl(K^b(W_r)\bigr)_{r\geq0,\ b\geq a}.
\tag{2.3}
$$

The cosimplicial differential is the alternating sum of pullbacks
along face maps, combined with $(-1)^r$ times the differential of
$K^\bullet$. In total degree $q$ this complex has the finite sum
$\bigoplus_{0\leq r\leq q-a}K^{q-r}(W_r)$.
