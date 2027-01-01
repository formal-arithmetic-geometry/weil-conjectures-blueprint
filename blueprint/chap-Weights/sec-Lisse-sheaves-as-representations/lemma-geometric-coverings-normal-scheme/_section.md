+++
id = "lemma-geometric-coverings-normal-scheme"
kind = "lemma"
title = "Geometric coverings of a normal scheme"
order = 1077
lean = ["AlgebraicGeometry.exists_connectedComponent_isFinite_etale_surjective"]
+++
Let $X$ be a nonempty [connected](stacks:004S) [normal](stacks:033I) [scheme](stacks:01IJ) [of finite type](stacks:01T1) over a
field. Let $p:Y\to X$ be [separated](stacks:01KK) and [étale](stacks:02GI). Suppose that for every
[valuation ring](stacks:00I9) $V$, with fraction field $K$, every commutative diagram

$$
\begin{CD}
\operatorname{Spec}K @>>> Y\\
@VVV @VVpV\\
\operatorname{Spec}V @>>> X
\end{CD}
$$

has a lift $\operatorname{Spec}V\to Y$. Then every [connected component](stacks:004S)
of $Y$ is [finite](stacks:01WH) [étale](stacks:02GI) and surjective over $X$.
