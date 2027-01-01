+++
kind = "proof"
of = "corollary-serre-duality-field-extension"
order = 1531
+++
We factor the duality on $C$ through a [finite](stacks:01WH) map to $\mathbf P^1_k$,
where the trace is an explicit residue, and check that each step is
compatible with extension of scalars.

A nonconstant rational function on $C$ extends to a [finite](stacks:01WH) map
$\phi:C\to\mathbf P^1_k$, which is [flat](stacks:01U3) because $\phi_*\mathcal O_C$ is
torsion free over the [discrete valuation rings](stacks:00IE) of $\mathbf P^1_k$. We
may construct the duality on $C$ as duality for $\phi$, given by the
dual of the finite locally free module $\phi_*\mathcal L$, followed by
duality on $\mathbf P^1_k$, whose trace $H^1(\mathbf P^1_k,\omega)\to k$
takes the coefficient of $t^{-1}dt$ in a Čech cocycle for the
standard cover. Both steps commute with extension of scalars, hence so
does the resulting pairing. Flat base change shows that
$g=\dim_kH^1(C,\mathcal O_C)$ is unchanged by field extension.
