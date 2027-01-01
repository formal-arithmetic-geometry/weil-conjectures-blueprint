+++
id = "proposition-pro-etale-coverings"
kind = "proposition"
title = "Coverings in the pro-étale site"
name_showing = false
order = 36
lean = ["AlgebraicGeometry.Scheme.ProEt.exists_finite_affine_of_mem_topology"]
uses = ["definition-ind-etale-pro-etale-weakly", "definition-small-pro-etale-site"]
+++
Let $U$ be an object of [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site).

1. If $U$ is [affine](stacks:01HW), every covering of $U$ can be refined by a finite
   [affine](stacks:01HW) covering, whose disjoint union is [affine](stacks:01HW) and [faithfully flat](stacks:0253)
   over $U$.
2. Every [étale](stacks:02GI) covering and every Zariski covering of $U$ is a
   [pro-étale covering](@definition-small-pro-etale-site).
