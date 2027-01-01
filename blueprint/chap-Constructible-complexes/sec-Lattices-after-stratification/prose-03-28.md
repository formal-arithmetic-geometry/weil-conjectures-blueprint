+++
id = "prose-03-28"
kind = "hidden"
title = "Lattices after stratification (1)"
order = 288
+++
We pass from statements with coefficients $\mathcal O_E/\pi_E^n$ to
statements with coefficients $E$ through integral [lattices](@definition-lattice). A [lisse](@definition-lisse-sheaves)
[$E_X$](@lemma-comparison-completed-coefficients)-module may fail to have a [lattice](@definition-lattice) on all of $X$, but it has one on
each stratum of a finite [stratification](stacks:09Y1)
(Lemma [lemma-lattices-after-finite-stratification]), and this is enough for
dévissage arguments. In particular, from the stratified statement we obtain the integral
generators of Lemma [lemma-integral-models](4).
Lemma [lemma-lattices-after-finite-stratification] is also the
first step in the proofs of the [uniform Ext bound](@lemma-uniform-ext-bound) and of the [degree bound for
proper direct image](@lemma-uniform-bound-proper-direct-image) in Chapter [chap-Construction-of-f]. On a
[connected](stacks:004S) [normal](stacks:033I) [scheme](stacks:01IJ), by contrast, there is a global [lattice](@definition-lattice), and [lisse](@definition-lisse-sheaves) $E$-sheaves are
representations of $\pi_1(X,\bar x)$; we prove this where it is used, in
Proposition [proposition-lattices-representations-normal-scheme].

On the nodal curve $X$ of Example [example-lattices-nodal-curve], the
sheaf $L$ has no global [lattice](@definition-lattice), and one [stratification](stacks:09Y1) step
repairs this. On the open stratum
$X\smallsetminus\{\text{node}\}\simeq\mathbf G_m$ the [torsor](stacks:03AH) is
trivial, so $L$ is constant there and has a [lattice](@definition-lattice). The node, with its
[reduced](stacks:01J0) structure, is the spectrum of a field, which is [normal](stacks:033I), and hence the
restriction of $L$ to the node has a [lattice](@definition-lattice) as well.
