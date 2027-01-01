+++
id = "lemma-inverse-image-coefficient-sheaves"
kind = "lemma"
title = "Inverse image of the coefficient sheaves"
order = 187
lean = ["AlgebraicGeometry.ProEtale.cartesianCoefficients"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "proposition-pro-etale-site-separably-closed", "corollary-finite-quotients-their-transition-maps", "definition-tate-twists", "definition-relative-picard-functor"]
+++
Let $f:X\to Y$ be a [morphism of schemes](stacks:01IJ).

1. For every admissible $\Lambda$, the canonical map
   $$
   f^{-1}\Lambda_Y\longrightarrow\Lambda_X
   $$
   is an isomorphism of sheaves of rings. If $\ell$ is invertible on $Y$,
   the same holds for its [Tate twists](@definition-tate-twists), including the twists of a finite
   ring $A$.
2. If $E\subset E'$ is a finite extension, then [$\mathcal O_{E',X}$](@lemma-comparison-completed-coefficients) is a
   finite free [$\mathcal O_{E,X}$](@lemma-comparison-completed-coefficients)-module and [$E'_X$](@lemma-comparison-completed-coefficients) is a finite free
   [$E_X$](@lemma-comparison-completed-coefficients)-module.
