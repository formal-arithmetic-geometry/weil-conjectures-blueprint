+++
kind = "proof"
of = "proposition-relative-affine-line"
order = 1358
uses = ["lemma-integral-models", "proposition-proper-direct-image-constructible-complexes", "proposition-six-operations-dctf", "lemma-subobjects-quotients-weil-sheaves", "proposition-weights-under-usual-operations", "lemma-finite-quasi-finite-direct-images", "theorem-pure-lisse-sheaves-over-relative", "lemma-weights-exact-sequence"]
+++
We stratify the target so that over each stratum, $G$ is [lisse](@definition-lisse-sheaves) off a
[subscheme](stacks:01IO) that is [finite](stacks:01WH) over the base. On the [lisse](@definition-lisse-sheaves) part the
projection is a relative affine curve, and we apply
Theorem [theorem-pure-lisse-sheaves-over-relative]. On the finite
part it is [quasi-finite](stacks:01TD), and we apply
Lemma [lemma-finite-quasi-finite-direct-images].

Take a finite [mixed filtration](@definition-weights) of $G$. In the long exact
sequences of $R^ip_!$ for its steps, the bound $w+i$ passes from the
[pure](@definition-weights) quotients to $G$ by Lemma [lemma-weights-exact-sequence]. We
may therefore assume that $G$ is [pure](@definition-weights) and [constructible](@definition-constructible-sheaves) of weight
$v\leq w$.

Suppose first that the target $Y_0=\operatorname{Spec}R$ is [integral](stacks:01OK)
and [affine](stacks:01HW), so that $\mathbf A^1_{Y_0}$ is [integral](stacks:01OK). We construct the
strata as follows. Choose a dense open $U$ on which $G$ is [lisse](@definition-lisse-sheaves). Since the
locus where $G$ is [lisse](@definition-lisse-sheaves) is stable under Frobenius, we may replace
$U$ by the intersection of its finitely many Frobenius conjugates. Then
$U$ is defined over $k_0$, and so are the ideal $I\subset R[T]$ of its
[reduced](stacks:01J0) complement and the choices below. If the complement is
nonempty, choose a nonzero $g\in I$ and invert its nonzero leading
coefficient $b$. Then over $R_b$ the polynomial $b^{-1}g$ is monic and
vanishes in $R_b[T]/I$. Hence the image of $T$ is integral over $R_b$,
and $R_b[T]/I$ is generated as an $R_b$-module by the powers $T^k$ with
$k<\deg g$. In particular $R_b[T]/I$ is finite over $R_b$; if $g$ has
degree zero, the complement is empty over $D(b)$.

Over $D(b)$ the complement is therefore [finite](stacks:01WH), hence [quasi-finite](stacks:01TD). The
open $U$ is [smooth](stacks:01V5) of [relative dimension](stacks:02NJ) one over $D(b)$, and each of its
fibres is an affine line minus finitely many points. So $U\to D(b)$
satisfies the hypotheses of
Theorem [theorem-pure-lisse-sheaves-over-relative]. Applying that
theorem on $U$ and
Lemma [lemma-finite-quasi-finite-direct-images] on the complement,
we obtain the bound over $D(b)$ from
Lemma [lemma-weight-bounds-partitions](1).

For a general target we argue by induction on $\dim Y_0$. Since
nilpotents do not change the [étale site](stacks:021B), we may replace $Y_0$ by its
reduction. Take disjoint [integral](stacks:01OK) [affine](stacks:01HW) opens containing the [generic
points](stacks:004X) of its components, and perform this construction on each of
them. Their union is open, and its complement has smaller dimension.
The case of dimension zero is contained in the construction, because a
[reduced](stacks:01J0) zero-dimensional [scheme](stacks:01IJ) is a finite disjoint union of [integral](stacks:01OK)
[affine](stacks:01HW) pieces. In general, the restriction of $G$ over the closed
complement is again [mixed](@definition-weights) of weights at most $w$, and the inductive
hypothesis gives the bound there.
Lemma [lemma-weight-bounds-partitions](2), applied to the open
union and its closed complement in the target, gives the bound over
all of $Y_0$.
