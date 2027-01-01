+++
id = "prose-A-10"
kind = "hidden"
title = "Elimination of indeterminacy (2)"
order = 1426
+++
On an [affine](stacks:01HW) open $\operatorname{Spec}(R)$, write
$I=(a_1,\ldots,a_r)$. The charts of the [blow-up](stacks:01OG) have rings

$$
R[I/a_i]=\bigl((\bigoplus_{m\geq0}I^mt^m)_{a_it}\bigr)_0.
$$

This is the degree-zero part of the localization at $a_it$ of the
Rees algebra, where $t$ is a variable of degree one. It is the quotient
of $R[x_1,\ldots,x_r]/(a_ix_j-a_j)_j$ by its $a_i$-power torsion, that
is, by the elements killed by some power of $a_i$, and this torsion can
be nonzero. In the
chart $R[I/a_i]$, the element $a_i$ is a nonzerodivisor and generates
the extended ideal $IR[I/a_i]$. In other words, the center becomes an
[effective Cartier divisor](stacks:01WR). The [blow-up](stacks:01OG) is an isomorphism away from the
center. Since $I$ is finitely generated, the [blow-up](stacks:01OG) of an [affine](stacks:01HW) base
is a [closed subscheme](stacks:01IO) of a projective space over it, and therefore $b$
is [proper](stacks:01W1). These constructions glue under restriction to opens.

We first use [admissible blow-ups](@definition-admissible-blow-up) to restore density. A
[compactification](@definition-compactification-refinement) may contain components or embedded components
supported in the boundary. [Blowing up](stacks:01OG) the boundary removes them, because
after the [blow-up](stacks:01OG) the boundary is cut out locally by a nonzerodivisor.
