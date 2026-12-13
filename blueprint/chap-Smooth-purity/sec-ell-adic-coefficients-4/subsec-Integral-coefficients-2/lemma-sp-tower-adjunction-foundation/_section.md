+++
id = "lemma-sp-tower-adjunction-foundation"
kind = "lemma"
title = "Reduction to towers is left adjoint to the derived limit"
name_showing = false
order = 777
lean = ["WeilConjectures.coefficientDerivedSystemEvaluationCalculus", "WeilConjectures.purNormalizedReconstruction"]
uses = ["definition-small-pro-etale-site"]
+++
The functor $\operatorname{red}_TM=(M/\ell^n)_n$ is left adjoint to
$R\varprojlim:D(\operatorname{Tow}(T))\to D(T_{\mathrm{pro}\acute{e}t},\mathcal O_E)$, with unit the
[derived completion map](@definition-derived-adic-completeness) $M\to R\varprojlim_nM/\ell^n$. This adjunction restricts to an
equivalence between [$\Dbc(T,\mathcal O_E)$](@definition-constructible-sheaves) and the normalized constructible towers.
