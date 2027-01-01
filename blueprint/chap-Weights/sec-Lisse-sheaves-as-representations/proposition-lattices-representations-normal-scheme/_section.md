+++
id = "proposition-lattices-representations-normal-scheme"
kind = "proposition"
title = "Lattices and representations on a normal scheme"
order = 1083
lean = ["AlgebraicGeometry.ProEtale.exists_lisseMonodromy", "AlgebraicGeometry.ProEtale.exists_lisseMonodromy_of_isIntegrallyClosed_stalk"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local"]
+++
Let $X$ be a nonempty [connected](stacks:004S) [normal](stacks:033I) [scheme](stacks:01IJ) [of finite type](stacks:01T1) over a
field, let $E/\mathbf Q_\ell$ be finite, and fix a [geometric point](stacks:03PO) $\bar x$. By
Lemma [lemma-global-lattice-normal-scheme], every [lisse](@definition-lisse-sheaves) [$E_X$](@lemma-comparison-completed-coefficients)-module $L$
contains a [lisse](@definition-lisse-sheaves) [$\mathcal O_{E,X}$](@lemma-comparison-completed-coefficients)-submodule $M$ with $M[1/\ell]=L$ and
$M\simeq\varprojlim_nM/\pi_E^nM$, whose reductions are [finite locally
constant](stacks:093Q) étale sheaves. The fibre functor at $\bar x$,
$L\mapsto\bigl(\varprojlim_n(M/\pi_E^nM)_{\bar x}\bigr)\otimes_{\mathcal O_E}E$,
does not depend on the choice of $M$ up to canonical isomorphism, and it
gives an equivalence between [lisse](@definition-lisse-sheaves) [$E_X$](@lemma-comparison-completed-coefficients)-modules and finite-dimensional
continuous $E$-representations of the ordinary [profinite group](stacks:0BR2)
$\pi_1(X,\bar x)$.
