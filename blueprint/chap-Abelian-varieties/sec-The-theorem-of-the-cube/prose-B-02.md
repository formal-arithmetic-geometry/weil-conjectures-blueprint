+++
id = "prose-B-02"
kind = "hidden"
title = "The theorem of the cube (1)"
order = 1476
+++
The [theorem of the cube](@theorem-theorem-cube) says that an [invertible sheaf](stacks:01CS) $\mathcal L$ on
$X\times Y\times Z$, with $X,Y$ complete [varieties](stacks:020D) and $Z$ [connected](stacks:004S),
that is trivial on
the three slices through a point $(x,y,z)$ is trivial. To prove it, we
view $\mathcal L$ as a family of [invertible sheaves](stacks:01CS) on $X\times Y$
parametrized by $Z$. Following [Stacks, [0BEZ](https://stacks.math.columbia.edu/tag/0BEZ)], we then consider the set of
points of $Z$ over which the sheaf is trivial. This set is closed, by
semicontinuity. It is also open, by a computation of $H^0$ and $H^1$
near such a point. Since it contains $z$ and $Z$ is [connected](stacks:004S), it is
all of $Z$. The openness uses the triviality on the two slices
$x\times Y\times Z$ and $X\times y\times Z$, and with only two factors
it fails.
