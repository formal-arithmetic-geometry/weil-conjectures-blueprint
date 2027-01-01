+++
id = "prose-06-13"
kind = "hidden"
title = "Coordinate projections (1)"
order = 569
+++
To control $Rj_*F$ for an [open immersion](stacks:01IO) $j:X\hookrightarrow Y$ over $S$,
with $Y$ [projective](stacks:01W8) over $S$, we cover most of $Y$ by opens where the
induction hypothesis applies and treat the rest separately. On a chart $Y_\alpha$, a coordinate function $t:Y_\alpha\to\mathbf A^1_S$ lets us view $X\cap Y_\alpha$ over the new base $\mathbf A^1_S$, over which its generic fibre has one
dimension less. Hence the induction hypothesis in
Theorem [theorem-generic-constructibility-base-change-rj] gives
[constructibility](@definition-constructible-sheaves) and base change over a dense open of $\mathbf A^1_S$.
The preimages of these opens, however, do not cover $Y$. Take for instance
$Y=\mathbf P^1_S$ with the two standard charts: there a point is missed only if
each of the coordinates $x$ and $1/x$ defined there takes an excluded
value. After shrinking $S$, the leftover set is therefore a closed subset
[finite](stacks:01WH) over $S$. Lemma [lemma-coordinate-projections] shows that the same holds in general.

On the leftover finite part we cannot argue by dimension again. We do not
have to, since a finite direct image is exact and conservative. This means
that on a subset [finite](stacks:01WH) over $S$, the [constructibility](@definition-constructible-sheaves) of a sheaf can be
read off from its direct image to $S$.
Lemma [lemma-detection-proper-direct-image] turns this into a
criterion. If a complex is already [constructible](@definition-constructible-sheaves) away from such a subset,
a proper direct image to $S$ detects whether it is [constructible](@definition-constructible-sheaves)
everywhere. In the [smooth](stacks:01V5) case this direct image is $R(bj)_*F$, which
Lemma [lemma-smooth-morphisms-locally-constant-sheaves] controls. For
this reason the induction passes through the [smooth](stacks:01V5) case first.
