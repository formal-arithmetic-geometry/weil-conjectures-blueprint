+++
id = "proposition-sp-integral-towers"
kind = "proposition"
title = "Integral constructible complexes as towers"
name_showing = false
order = 774
lean = ["AlgebraicGeometry.Etale.exists_normalizedTower_and_boundedConstructibleIntegral_iff", "AlgebraicGeometry.ProEtale.boundedConstructible_of_derivedCompleteIntegers"]
uses = ["definition-constructible-sheaves"]
+++
1. For $K\in\Dbc(T,\mathcal O_E)$ there are integers $a\le b$ such that
   every reduction $K/\ell^n$ lies in [$D^b_{\mathrm{ctf}}(T_{\mathrm{pro}\acute{e}t},\mathcal O_E/\ell^n)$](@definition-constructible-sheaves),
   with cohomology and [Tor amplitude](@definition-constructible-sheaves) in $[a,b]$.
2. If $K\in D(T_{\mathrm{pro}\acute{e}t},\mathcal O_E)$ is [derived complete](@definition-derived-adic-completeness) and $K/\ell$
   lies in [$D^b_{\mathrm{ctf}}(T_{\mathrm{pro}\acute{e}t},\mathcal O_E/\ell)$](@definition-constructible-sheaves), then $K\in\Dbc(T,\mathcal O_E)$.
