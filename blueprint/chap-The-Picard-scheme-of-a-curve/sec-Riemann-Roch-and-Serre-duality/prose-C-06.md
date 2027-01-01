+++
id = "prose-C-06"
kind = "hidden"
title = "Riemann–Roch and Serre duality (2)"
order = 1529
+++
For $C=\mathbf P^1_k$ and $\mathcal L=\mathcal O(d)$ with $d\geq0$, the
sections are the binary forms of degree $d$, a space of dimension
$d+1=\deg\mathcal L+1-0$, and $\omega=\mathcal O(-2)$ has degree $-2=2g-2$.

We quote the theorem from [Stacks, [0B5B](https://stacks.math.columbia.edu/tag/0B5B)], where it is proved for [smooth](stacks:01V5)
curves and the duality is given by the residue trace on differentials.
We prove its compatibility with field extension in
Corollary [corollary-serre-duality-field-extension] below. For the displayed vanishing, recall that a nonzero
section of an [invertible sheaf](stacks:01CS) on an [integral](stacks:01OK) curve has an effective
divisor of zeros. Hence an [invertible sheaf](stacks:01CS) of negative degree has no
nonzero section. If $\deg\mathcal L>2g-2$, then
$\omega_{C/k}\otimes\mathcal L^{-1}$ has negative degree, and
$H^1(C,\mathcal L)=0$ by duality. The dimension formula then follows from
[Riemann–Roch](@theorem-riemann-roch-coherent-serre-duality). For $\mathcal L=\mathcal O_C$ the duality gives
$\dim_kH^0(C,\omega_{C/k})=\dim_kH^1(C,\mathcal O_C)=g$.

The [Picard scheme](@definition-relative-picard-functor) is constructed over a separably closed field, but its
points are tested over arbitrary extensions. Hence [Riemann–Roch](@theorem-riemann-roch-coherent-serre-duality) and
[coherent base change](@lemma-coherent-base-change-invertible-sheaves) must be compatible with extension of the ground
field, and for duality we need this for the pairing itself, not only
for the dimensions.
