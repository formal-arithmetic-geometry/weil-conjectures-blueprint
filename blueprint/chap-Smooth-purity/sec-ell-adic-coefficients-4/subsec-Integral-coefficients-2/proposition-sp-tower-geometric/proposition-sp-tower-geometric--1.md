+++
id = "proposition-sp-tower-geometric--1"
kind = "proposition"
title = "The adjunction $Rf_!\\dashv f^!$ on constructible towers (1)"
name_showing = false
order = 780001
aliases = ["bp-r235-1"]
lean = ["WeilConjectures.ExceptionalIntegralReconstruction.exceptionalIntegralNormalizedAdjunction", "WeilConjectures.ExceptionalIntegralReconstruction.Systems.nonempty_evaluation_exceptional_iso"]
+++
There is an adjunction

$$
Rf_{!,\bullet}\dashv f_\bullet^!
\quad\text{between the constructible towers on }X\text{ and on }Y.
\tag{9.18}
$$

At level $n$ its unit and counit are those of the finite adjunction, so
$(f_\bullet^!C_\bullet)_n\simeq f^!_{\mathcal O_E/\ell^n}C_n$, and the reduction maps of
$f_\bullet^!C_\bullet$ are $f^!$ of those of $C_\bullet$ composed with the comparisons $c$
of Lemma [lemma-sp-reduction].
