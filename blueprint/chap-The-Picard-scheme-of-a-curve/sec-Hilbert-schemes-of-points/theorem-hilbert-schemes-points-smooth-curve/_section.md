+++
id = "theorem-hilbert-schemes-points-smooth-curve"
kind = "theorem"
title = "Hilbert schemes of points on a smooth curve"
order = 1537
lean = ["AlgebraicGeometry.IsHilbertSubscheme.isInvertible", "AlgebraicGeometry.hilbertPresheaf_curve_representable", "AlgebraicGeometry.isIso_of_representableBy_hilbertPresheaf_zero", "AlgebraicGeometry.isRelativeEffectiveCartier_universal_hilbertPresheaf"]
uses = ["definition-relative-picard-functor"]
+++
The functor $\operatorname{Hilb}^{d}_{C/k}$ is represented by a [smooth](stacks:01V5) [proper](stacks:01W1) geometrically
integral $k$-[scheme](stacks:01IJ) of dimension $d$, with $\operatorname{Hilb}^{0}_{C/k}=\operatorname{Spec}k$.
Its $T$-points are precisely the [relative effective Cartier divisors](stacks:062T)
that are finite locally free of degree $d$. It has a universal
divisor $D_d\subset C\times_k\operatorname{Hilb}^{d}_{C/k}$ and an associated [invertible sheaf](stacks:01CS)
$\mathcal O(D_d)$.
