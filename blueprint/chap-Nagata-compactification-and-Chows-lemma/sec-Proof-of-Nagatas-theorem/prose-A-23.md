+++
id = "prose-A-23"
kind = "hidden"
title = "Proof of Nagata's theorem (1)"
order = 1464
+++
Over a [Noetherian](stacks:01OV) base, the theorem follows from
Proposition [proposition-compactifying-union-two-opens] by induction over an [affine](stacks:01HW) cover
whose members overlap densely. Each [affine](stacks:01HW) piece is compactified by its
closure in a projective space. The proposition then compactifies the
union of the first $r$ pieces with the next one. It requires the
overlap to be dense, because its valuative criterion only tests maps
from spectra of [valuation rings](stacks:00I9) whose [generic point](stacks:004X) maps into the
overlap. Lemma [lemma-affine-covers-dense-intersection] provides a
cover whose total intersection contains all [generic points](stacks:004X) of $X$.

Over a general qcqs base we use Noetherian approximation. This works because a morphism [of finite presentation](stacks:01TP) is the base change of one over a [Noetherian](stacks:01OV) [scheme](stacks:01IJ),
and [compactifications](@definition-compactification-refinement) are stable under base change. A morphism that is only [of finite type](stacks:01T1), however, need not descend in this way. We therefore first
embed $X$ as a [closed subscheme](stacks:01IO) of a [scheme](stacks:01IJ) [of finite presentation](stacks:01TP) over
$S$, and take the closure of $X$ in a [compactification](@definition-compactification-refinement) of the latter.
