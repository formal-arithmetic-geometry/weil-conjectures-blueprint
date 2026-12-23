+++
id = "proposition-sp-tower-geometric"
kind = "proposition"
title = "The adjunction $Rf_!\\dashv f^!$ on constructible towers"
name_showing = false
order = 780
lean = ["WeilConjectures.ExceptionalIntegralReconstruction.exceptionalIntegralNormalizedAdjunction", "WeilConjectures.ExceptionalIntegralReconstruction.Systems.nonempty_evaluation_exceptional_iso", "WeilConjectures.ExceptionalIntegralReconstruction.exceptionalIntegralSystemExistence"]
+++
There is an adjunction

$$
Rf_{!,\bullet}\dashv f_\bullet^!
\quad\text{between the constructible towers on }X\text{ and on }Y.
\tag{9.18}
$$

At level $n$ its unit and counit are those of the finite adjunction, so
$(f_\bullet^!C_\bullet)_n\simeq f^!_{\mathcal O_E/\ell^n}C_n$, and the reduction maps of
$f_\bullet^!C_\bullet$ are [$f^!$](@theorem-existence-exceptional-inverse-image) of those of $C_\bullet$ composed with the comparisons $c$
of Lemma [lemma-sp-reduction].
