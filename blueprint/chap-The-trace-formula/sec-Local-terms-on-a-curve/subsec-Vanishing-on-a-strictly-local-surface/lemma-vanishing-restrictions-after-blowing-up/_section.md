+++
id = "lemma-vanishing-restrictions-after-blowing-up"
kind = "lemma"
title = "Vanishing of restrictions after blowing up"
order = 979
lean = ["AlgebraicGeometry.Etale.sectionsRestriction_app_eq_zero_of_tangentConesMeetAtOrigin"]
+++
Let $T$ be the strict localization of a [smooth](stacks:01V5) surface at a closed
point $t$. Let $H$ be a [regular](stacks:02IS) curve through $t$, and let $D$ and $C$ be [reduced](stacks:01J0)
closed curves through $t$ such that the tangent cone of $D$ at $t$ meets
the tangent cones of $C$ and of $H$ only in $0$.
Let $j':T-(D\cup H)\hookrightarrow T-D$ be the [open immersion](stacks:01IO) and let $N$ be a bounded
complex on $T-(D\cup H)$ with [finite locally constant](stacks:093Q) cohomology and
finite $\ell$-group monodromy. Then the restriction map

$$
R\Gamma(T-D,j'_!N)\longrightarrow
R\Gamma(C-t,(j'_!N)|_{C-t})
$$

is zero in $D(A)$.
