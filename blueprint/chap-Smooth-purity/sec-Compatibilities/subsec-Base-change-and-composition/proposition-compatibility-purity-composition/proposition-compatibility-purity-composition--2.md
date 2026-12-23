+++
id = "proposition-compatibility-purity-composition--2"
kind = "proposition"
title = "Integral coefficients"
order = 801004
aliases = ["bp-r240-2"]
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.PadicIntegersRingObj.smoothPurityIso_hom_app_comp", "AlgebraicGeometry.ProEtale.CondensedRing.PadicIntegersRingObj.smoothOrientation_comp"]
+++
For $K\in D^b_{\mathrm{ctf}}(Z_{\mathrm{pro}\acute{e}t},\mathcal O_E)$,
the map $\gamma_{g\circ f}(K)$ of (9.2) is the composite

$$
\begin{aligned}
(g\circ f)^{*}K(d+e)[2d+2e]
&\simeq f^{*}\bigl(g^{*}K(e)[2e]\bigr)(d)[2d]\\
&\xrightarrow{\ f^{*}(\gamma_g(K))(d)[2d]\ }
f^{*}\bigl(g^!K\bigr)(d)[2d]\\
&\xrightarrow{\ \gamma_f(g^!K)\ }
f^!g^!K
\simeq(g\circ f)^!K
\end{aligned}
$$

in $D^b_{\mathrm{ctf}}(X_{\mathrm{pro}\acute{e}t},\mathcal O_E)$, where the coefficient $\mathcal O_E$ is omitted
from the displayed composite.
