+++
id = "lemma-lattices-lisse-e-sheaves"
kind = "lemma"
title = "Lattices in lisse $E$-sheaves"
order = 260
lean = ["AlgebraicGeometry.ProEtale.exists_lisse_lattice_class_sheaf", "AlgebraicGeometry.ProEtale.CondensedRing.continuousLisse_etale_lattice", "AlgebraicGeometry.ProEtale.exists_lisse_lattice_etale_local"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "proposition-pro-etale-site-separably-closed", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "definition-lattice"]
+++
Let $E/\mathbf Q_\ell$ be finite and let $L$ be a [lisse](@definition-lisse-sheaves) [$E_X$](@lemma-comparison-completed-coefficients)-module. The sheaf on
[$X_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site) of [lattices](@definition-lattice) in $L$ is represented
by a [separated](stacks:01KK) surjective [étale](stacks:02GI) $X$-[scheme](stacks:01IJ), with a universal [lattice](@definition-lattice).
In particular, $L$ admits a [lattice](@definition-lattice) étale locally on $X$.
