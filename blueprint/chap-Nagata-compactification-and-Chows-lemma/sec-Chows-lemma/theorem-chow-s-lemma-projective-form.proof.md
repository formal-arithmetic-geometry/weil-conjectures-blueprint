+++
kind = "proof"
of = "theorem-chow-s-lemma-projective-form"
order = 1472
uses = ["lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open"]
+++
We take the [immersion](stacks:01IO) into projective space given by the Stacks
Project and show that properness of $X$ makes it closed. The second
assertion then follows by writing $i_X$ as a graph followed by a base
change of $i_S$.

The version of Chow's lemma in [Stacks, [0202](https://stacks.math.columbia.edu/tag/0202)] gives a [proper](stacks:01W1)
surjection $\pi:\widetilde X\to X$ and an [immersion](stacks:01IO)
$i_S:\widetilde X\to\mathbf P^n_S$ for every [separated](stacks:01KK)
$X\to S$ [of finite type](stacks:01T1) with $S$ qcqs. It is deduced from the [Noetherian](stacks:01OV)
case by the approximation argument in the proof of
Theorem [theorem-nagata-s-compactification-theorem], using the embedding of $X$ into a
[scheme](stacks:01IJ) [of finite presentation](stacks:01TP) [Stacks, [01ZJ](https://stacks.math.columbia.edu/tag/01ZJ)]. In our situation, moreover, $f$ and $\pi$ are [proper](stacks:01W1), so $\widetilde X$
is [proper](stacks:01W1) over $S$. Now a map from a [proper](stacks:01W1) $S$-[scheme](stacks:01IJ) to a [separated](stacks:01KK)
$S$-[scheme](stacks:01IJ) is [proper](stacks:01W1), because its graph is closed and the projection of
the product to the target is [proper](stacks:01W1). Hence $i_S$ is a [proper](stacks:01W1) [immersion](stacks:01IO). Its image is therefore closed, and
$i_S$ is a [closed immersion](stacks:01IO).

For the second assertion, we factor $i_X$ as the graph of $\pi$
followed by the base change of $i_S$:

$$
\widetilde X\longrightarrow\widetilde X\times_SX
\longrightarrow\mathbf P^n_S\times_SX.
$$

The first arrow is closed because $X\to S$ is [separated](stacks:01KK), and the
second is closed because $i_S$ is. Their composite is $i_X$. Since
$\pi$ is $i_X$ followed by the projection $\mathbf P^n_X\to X$, it is
[projective](stacks:01W8), and so is $f\pi=q_Si_S$.
