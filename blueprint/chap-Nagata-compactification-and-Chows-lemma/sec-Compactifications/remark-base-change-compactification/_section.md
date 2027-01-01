+++
id = "remark-base-change-compactification"
kind = "remark"
title = "Base change of a compactification"
order = 1422
+++
For every $S'\to S$, the base change of a [compactification](@definition-compactification-refinement) is an [open
immersion](stacks:01IO) followed by a [proper](stacks:01W1) morphism, which suffices to define
the [direct image with compact support](@proposition-construction-independence-rf-shriek) of $X\times_SS'\to S'$. When the
base-changed ambient [scheme](stacks:01IJ) is [Noetherian](stacks:01OV), as for [schemes](stacks:01IJ) [of finite
type](stacks:01T1) over $k$, Lemma [lemma-passing-schematic-closure] shows that
this direct image agrees with the one defined by the schematic closure.

Schematic closure
commutes with flat base change
(Lemma [lemma-schematic-closure-uniqueness]), and so does schematic
density, but density can be lost under an arbitrary base change. In that case the schematic
closure of $X\times_SS'$ in $\overline X\times_SS'$ is a [dense
compactification](@definition-compactification-refinement), and a base-changed [common refinement](@definition-compactification-refinement) can be replaced
by its closure in the same way. The comparisons in the main text are
made on a further [common refinement](@definition-compactification-refinement), where they are canonical by
uniqueness.
