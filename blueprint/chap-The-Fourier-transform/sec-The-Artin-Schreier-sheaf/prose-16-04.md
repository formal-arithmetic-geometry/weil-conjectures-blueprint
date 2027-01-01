+++
id = "prose-16-04"
kind = "hidden"
title = "The Artin–Schreier sheaf (3)"
order = 1224
+++
[Fourier inversion](@proposition-fourier-inversion) integrates the kernel over a whole fibre
$\mathbf A^r$ of a [vector bundle](stacks:062M), so we need the vanishing on
$\mathbf A^r$ and not only on the line. In coordinates in which the
linear form is the first coordinate, the integral over $\mathbf A^r$ is
a product of an integral over the line and one over $\mathbf A^{r-1}$,
and the [Künneth formula](@lemma-kunneth-formula-compact-supports) makes this precise.

Let $f:X\to S$ and $g:Y\to S$ be [separated](stacks:01KK) morphisms [of finite type](stacks:01T1),
let $p_1:X\times_SY\to X$ and $p_2:X\times_SY\to Y$ be the projections,
and let $h=f\circ p_1:X\times_SY\to S$ be the structure map. For
complexes $K$ on $X$ and $L$ on $Y$ we put
$K\boxtimes_SL=p_1^*K\otimes p_2^*L$.
