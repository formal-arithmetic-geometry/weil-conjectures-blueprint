+++
id = "prose-A-12"
kind = "hidden"
title = "Elimination of indeterminacy (4)"
order = 1432
+++
Over a chart of $T'$ where $E$ has equation $a$ and $W\times_TT'$ is
[affine](stacks:01HW) with ring $B$, the ring of the [strict transform](@definition-strict-transform) is

$$
B/\{b\in B:\ a^nb=0\text{ for some }n\geq0\}.
$$

If $U$ is the complement of the center, this is exactly the schematic
closure of $W_U$ in $W\times_TT'$, the object that occurs in
the [elimination of indeterminacy](@theorem-elimination-indeterminacy).
By [Stacks, [080E](https://stacks.math.columbia.edu/tag/080E)], the [strict transform](@definition-strict-transform) is the [blow-up](stacks:01OG) of $W$ in the
pulled-back ideal, so it is [proper](stacks:01W1) over $W$.

In the proofs below we construct [blow-ups](stacks:01OG) locally and one after
another. By the next lemma, finitely many such constructions combine
into a single $U$-[admissible blow-up](@definition-admissible-blow-up) of $T$.
