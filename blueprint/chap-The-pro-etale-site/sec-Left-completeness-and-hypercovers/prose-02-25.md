+++
id = "prose-02-25"
kind = "hidden"
title = "Left completeness and hypercovers (1)"
order = 96
+++
An unbounded complex on [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site) is determined by its
bounded-below truncations, and its cohomology is computed from theirs
by a [derived limit](stacks:08TC). On the [étale site](stacks:021B) of a [scheme](stacks:01IJ) of infinite
cohomological dimension this can fail, whereas on [$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site) it holds because
products are exact, so that the [Milnor sequence](@proposition-milnor-sequence) applies.

Left completeness (Proposition [proposition-left-completeness]) lets
us treat an unbounded complex as the [derived limit](stacks:08TC) of bounded below ones,
to which injective resolutions and the comparison theorems apply. In
this way we prove the unbounded comparison of
Proposition [proposition-unbounded-comparison-finite-coefficients].

For bounded below complexes we also give an explicit model of cohomology.
On a [quasi-compact](stacks:005A) [quasi-separated](stacks:01KK) object $U$,
Proposition [proposition-weakly-contractible-hypercovers] provides a
hypercover all of whose terms $W_r$ are [affine](stacks:01HW) [weakly contractible](@definition-weak-contractibility). Since these
terms have no higher cohomology, the hypercover spectral sequence
collapses, and $R\Gamma(U,K)$ is the total complex of the sections
$K^b(W_r)$. This model has a consequence we use later. Namely, in each total degree
only finitely many terms occur, and evaluation on each $W_r$ commutes with
filtered colimits. Hence cohomology commutes with filtered colimits of
uniformly bounded below complexes
(Corollary [corollary-continuity-cohomology]). We use this to show that
cohomology and direct images commute with inverting $\ell$ and with
extension of scalars to $\overline{\mathbf Q}_\ell$, the colimit over the finite extensions
$E'$ of $E$.
