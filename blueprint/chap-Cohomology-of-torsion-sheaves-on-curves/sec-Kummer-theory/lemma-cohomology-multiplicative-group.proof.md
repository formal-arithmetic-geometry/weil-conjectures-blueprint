+++
kind = "proof"
of = "lemma-cohomology-multiplicative-group"
order = 1577
uses = ["proposition-etale-implications", "proposition-topos-functoriality", "proposition-pro-etale-affines-form-basis", "theorem-classical-sheaves-essential-image", "lemma-acyclicity-pulled-back-injectives", "lemma-acyclic-resolutions", "definition-compactification-refinement", "lemma-finite-direct-images", "lemma-p-torsion-affine-curve-characteristic", "lemma-finite-morphisms-cohomology", "lemma-sheaves-finite-support-finite-morphisms"]
+++
We compute on $C_{\acute{e}t}$. In degree one, descent for [invertible modules](stacks:01CS)
identifies $\mathbf G_m$-[torsors](stacks:03AH) with [line bundles](stacks:01CS). In degrees at least two, by contrast, the vanishing comes from Tsen's theorem, which we prove first (see
also [Stacks, [03RM](https://stacks.math.columbia.edu/tag/03RM)]). There are three steps: Tsen's theorem,
proved by counting dimensions with [Riemann–Roch](@theorem-riemann-roch-coherent-serre-duality); the vanishing of the
Brauer group and of the Galois cohomology of $k(C)$; and the passage from
the [generic point](stacks:004X) to $C$ by the divisor sequence.

Tsen's theorem says that $k(C)$ is $C_1$, that is, a homogeneous form
of degree $d$ in $m>d$ variables with coefficients in $k(C)$ has a
nonzero zero.  To see this, let $\overline C$ be the [smooth](stacks:01V5) [proper](stacks:01W1) model
of $k(C)$, of [genus](stacks:0BY7) $g$, choose an effective divisor $D$ on
$\overline C$ bounding the poles of all coefficients, and let the
unknowns range over $H^0(\overline C,\mathcal O(NH))$ for an effective divisor
$H$ of positive degree.  The value of the form then lies in
$H^0(\overline C,\mathcal O(dNH+D))$.  Once $N\deg H>2g-2$, we know both
dimensions by Theorem [theorem-riemann-roch-coherent-serre-duality].  In
terms of bases, the $m$ unknowns amount to $m(N\deg H+1-g)$ unknowns in
$k$. Each coordinate of the value, in a basis of the target space, is a
homogeneous polynomial of degree $d$ in these unknowns, so the vanishing
of the value amounts to $dN\deg H+\deg D+1-g$
homogeneous polynomial equations in them.  The number of unknowns minus the number of equations is
$(m-d)N\deg H+(m-1)(1-g)-\deg D$, which is positive for large $N$
because $m>d$.  Since $k$ is [algebraically closed](stacks:09GQ), homogeneous equations
in more unknowns than equations have a nonzero solution [Stacks, [03RD](https://stacks.math.columbia.edu/tag/03RD)].

The reduced norm form of a division algebra of degree $d>1$ over $k(C)$
has degree $d$ in $d^2>d$ variables and does not vanish on a nonzero
element.  Therefore Tsen's theorem implies that $\operatorname{Br}(k(C))=0$
[Stacks, [03RF](https://stacks.math.columbia.edu/tag/03RF)].  The same holds for every finite extension of $k(C)$,
since it is again the [function field](stacks:01RW) of a curve over $k$. This is enough for Galois cohomology, because a field all of
whose finite extensions have trivial Brauer group has
$H^q(K,(K^{\mathrm{sep}})^\times)=0$ for all $q\geq1$ [Stacks, [03R8](https://stacks.math.columbia.edu/tag/03R8)]; hence
this holds for $K=k(C)$. To pass from $k(C)$ to $C$ we use the divisor
sequence, which relates $\mathbf G_m$ on $C_{\acute{e}t}$ to the pushforward of the
multiplicative group at the [generic point](stacks:004X) and to skyscraper sheaves
$\mathbf Z$ at the closed points. Of these, the former has no higher cohomology by
this Galois vanishing, and the latter have none because the [residue
fields](stacks:07BI) are [algebraically closed](stacks:09GQ). Therefore, from the long exact cohomology sequence,
we conclude that $H^q(C_{\acute{e}t},\mathbf G_m)=0$ for $q\geq2$.

By Theorem [theorem-bounded-below-cohomology-comparison] these
identifications carry over to [$C_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site), and they are natural because
the comparison maps, the identification of [torsors](stacks:03AH) and the restriction
maps are functorial.
