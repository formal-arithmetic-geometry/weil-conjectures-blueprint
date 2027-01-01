+++
id = "lemma-p-torsion-affine-curve-characteristic"
kind = "lemma"
title = "$p$-torsion on an affine curve in characteristic $p$"
order = 1592
lean = ["AlgebraicGeometry.Scheme.sheafH_constantZMod_of_isAffine_of_charP"]
uses = ["definition-relative-picard-functor"]
+++
If $U$ is [affine](stacks:01HW) over an [algebraically closed](stacks:09GQ) field $k$ of
characteristic $p$, then, for the [classical](@definition-classical-pro-etale-sheaves) [constant sheaf](stacks:093Q) $\mathbf F_p$ and
$\varphi(a)=a^p$ on $\Gamma(U,\mathcal O_U)$, we have

$$
H^1(U,\mathbf F_p)=
\Gamma(U,\mathcal O_U)/(\varphi-1)\Gamma(U,\mathcal O_U),\qquad
H^q(U,\mathbf F_p)=0\quad(q>1).
$$
