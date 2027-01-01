+++
kind = "proof"
of = "proposition-pro-etale-site-separably-closed"
order = 174
uses = ["proposition-pro-etale-coverings", "proposition-pro-etale-affines-form-basis"]
+++
Since a [finitely presented](stacks:00F3) [étale](stacks:02GI) $\Omega$-algebra is a finite product of
copies of $\Omega$, filtered colimits of such algebras correspond,
under $\operatorname{Spec}$, to inverse limits of finite sets. Under this correspondence, faithfully
flat covering maps become surjections of [profinite sets](stacks:08ZX), and by
quasi-compactness every cover can be refined by a finite one, so the
[sites](stacks:00VH) are equivalent. The [topoi](stacks:00XA) then agree because the [pro-étale affines](@definition-ind-etale-pro-etale-weakly)
form a basis and sheaves are determined by their values on them. Finally, the
last assertion is the definition of the condensed ring
$\underline R$ of a topological ring $R$ given above, whose sections over a
[profinite set](stacks:08ZX) $S$ are the continuous maps $S\to R$; for discrete $R$
these are the locally constant functions, which are the sections of
the classical [constant sheaf](stacks:093Q).
