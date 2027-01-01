+++
id = "definition-ind-etale-pro-etale-weakly"
kind = "definition"
title = "Ind-étale, pro-étale and weakly étale morphisms"
order = 27
lean = ["Algebra.IndEtale", "RingHom.IndEtale", "AlgebraicGeometry.proAffineEtale", "AlgebraicGeometry.proAffineEtale_Spec_iff", "Algebra.WeaklyEtale", "AlgebraicGeometry.WeaklyEtale", "RingHom.WeaklyEtale"]
+++
A ring map $R\to B$ is *ind-étale* if
$B=\varinjlim_\alpha B_\alpha$ for a filtered system of [étale](stacks:02GI)
$R$-algebras $B_\alpha$. A *pro-étale affine over $X$* is a [scheme](stacks:01IJ)
$U=\varprojlim_iU_i$ that is the limit of a cofiltered system of [affine
schemes](stacks:01HW) $U_i$ [étale](stacks:02GI) over $X$. If $X=\operatorname{Spec}(R)$ is [affine](stacks:01HW),
the pro-étale affines over $X$ are the [schemes](stacks:01IJ)

$$
\operatorname{Spec}(B)=\varprojlim_\alpha
\operatorname{Spec}(B_\alpha)\longrightarrow X
$$

with $R\to B$ ind-étale.

A [scheme](stacks:01IJ) morphism $u:U\to X$ is *weakly étale* if $u$ and its
diagonal $\Delta_u:U\to U\times_XU$ are [flat](stacks:01U3).
