+++
id = "lemma-global-lattice-normal-scheme"
kind = "lemma"
title = "Global lattices on a normal scheme"
order = 1080
lean = ["AlgebraicGeometry.exists_isTwistedSection_compactOpenLattice_of_connectedSpace", "AlgebraicGeometry.exists_isTwistedSection_compactOpenLattice"]
uses = ["definition-ind-etale-pro-etale-weakly"]
+++
Let $X$ be a nonempty [connected](stacks:004S) [normal](stacks:033I) [scheme](stacks:01IJ) [of finite type](stacks:01T1) over a
field, and let $E/\mathbf Q_\ell$ be finite. Every [lisse](@definition-lisse-sheaves) [$E_X$](@lemma-comparison-completed-coefficients)-module $L$, in the
pro-étale coefficient category of Section [sec-Coefficient-rings],
contains a [lisse](@definition-lisse-sheaves) [$\mathcal O_{E,X}$](@lemma-comparison-completed-coefficients)-submodule $M$ with $M[1/\ell]=L$. The
reductions $M_n=M/\pi_E^nM$ are [finite locally constant](stacks:093Q) étale sheaves,
and $M\simeq\varprojlim_nM_n$.
