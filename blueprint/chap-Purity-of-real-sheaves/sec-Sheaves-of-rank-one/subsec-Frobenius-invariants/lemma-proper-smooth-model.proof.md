+++
kind = "proof"
of = "lemma-proper-smooth-model"
order = 1095
uses = ["theorem-nagata-s-compactification-theorem", "lemma-schematic-closure-uniqueness"]
+++
We compactify by [Nagata's theorem](@theorem-nagata-s-compactification-theorem) and then normalize. On a curve,
normality is the same as regularity, and over a perfect field
regularity is smoothness, so the [normalization](stacks:035N) is the model we want.

By Theorem [theorem-nagata-s-compactification-theorem], $U_0$ is an [open subscheme](stacks:01IO) of a
[proper](stacks:01W1) $k_0$-[scheme](stacks:01IJ), and we take the [reduced](stacks:01J0) closure of $U_0$ in it and
normalize this closure in $k_0(U_0)$.  Since a [scheme](stacks:01IJ) [of finite type](stacks:01T1)
over a field is Nagata, the [normalization](stacks:035N) is [finite](stacks:01WH)
[Stacks, [035B](https://stacks.math.columbia.edu/tag/035B), [035S](https://stacks.math.columbia.edu/tag/035S)], and it is an isomorphism over the [normal](stacks:033I)
open $U_0$.  The resulting [proper](stacks:01W1) [normal](stacks:033I) curve is [regular](stacks:02IS), because a
one-dimensional noetherian normal local domain is a [discrete valuation
ring](stacks:00IE). Hence it is [smooth](stacks:01V5) over the perfect field $k_0$
[Stacks, [0B8Y](https://stacks.math.columbia.edu/tag/0B8Y)].  Its boundary is zero-dimensional and [proper](stacks:01W1) over $k_0$,
hence [finite](stacks:01WH). Since $k_0$ is perfect, the [reduced](stacks:01J0) boundary is [étale](stacks:02GI).  After base change to $k$, the curve $U$ is dense and
[connected](stacks:004S), and therefore its closure $C$ is [connected](stacks:004S).  Finally, a
[proper](stacks:01W1) [scheme](stacks:01IJ) of dimension one over a field is [projective](stacks:01W8)
[Stacks, [0A26](https://stacks.math.columbia.edu/tag/0A26)].
