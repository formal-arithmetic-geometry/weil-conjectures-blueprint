+++
id = "prose-10-11"
kind = "hidden"
title = "Poincaré duality (1)"
order = 851
+++
Over an [algebraically closed](stacks:09GQ) field, [$D^b_{\mathrm{ctf}}(s,\Lambda)$](@definition-constructible-sheaves) is the category
of perfect $\Lambda$-complexes, and on it [$\mathbb D_s$](@definition-verdier-dual-evaluation) is
$R\!\operatorname{Hom}_\Lambda(-,\Lambda)$. For $f=a_X$ the first two [Verdier exchange
formulas](@corollary-verdier-exchange-formulas) therefore become dualities between compactly supported and ordinary
cohomology. This is global Verdier duality
(Theorem [theorem-global-verdier-duality]). It holds for every $X$ [of
finite type](stacks:01T1), [smooth](stacks:01V5) or not.

For [smooth](stacks:01V5) $X$ of pure dimension $d$ we have $\omega_X\simeq\Lambda_X(d)[2d]$.
For locally perfect $K$ the [Verdier dual](@definition-verdier-dual-evaluation) is therefore the ordinary dual $K^\vee$
twisted by $(d)[2d]$, and the counit of $Ra_{X!}\dashv a_X^!$ becomes the trace
map of Definition [definition-trace-map]. In this way [global duality](@theorem-global-verdier-duality) becomes
cup product followed by the trace.
