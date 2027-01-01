+++
id = "theorem-chow-s-lemma-projective-form"
kind = "theorem"
title = "Chow's lemma, projective form"
order = 1471
lean = ["AlgebraicGeometry.ProjectiveDomination.nonempty_of_isAffine", "AlgebraicGeometry.chow_relative_ample_geometric", "AlgebraicGeometry.chow_relative_ample"]
+++
Let $f:X\to S$ be [proper](stacks:01W1) with $S$ qcqs. There are a [proper](stacks:01W1)
surjection $\pi:\widetilde X\to X$ and a [closed immersion](stacks:01IO)
$i_S:\widetilde X\hookrightarrow\mathbf P^n_S$ such that
$f\pi=q_Si_S$, where $q_S:\mathbf P^n_S\to S$ is the projection. Moreover,

$$
i_X=(\pi,i_S):\widetilde X\hookrightarrow
X\times_S\mathbf P^n_S=\mathbf P^n_X
$$

is a [closed immersion](stacks:01IO). Both $\pi$ and $f\pi$ are [projective](stacks:01W8).
