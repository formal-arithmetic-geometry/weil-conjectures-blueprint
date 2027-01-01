+++
kind = "proof"
of = "lemma-finite-cover-projective-space"
order = 393
+++
Recall that $\mathbf P^n$ parametrizes binary forms of degree $n$
up to scalars, and the map $\sigma_n$ multiplies $n$ linear forms; over a field
it is the quotient of $(\mathbf P^1)^n$ by the symmetric group. Explicitly, we use the coefficients of a product of binary linear forms:

$$
\prod_{i=1}^n(x_iT+y_iU)
=\sum_{j=0}^nF_jT^{n-j}U^j,\qquad
\sigma_n\bigl(([x_i:y_i])_i\bigr)=[F_0:\cdots:F_n].
$$

Every $F_j$ is homogeneous of degree one in each pair $(x_i,y_i)$, and
the corresponding sections of $\mathcal O(1,\ldots,1)$ have no common
zero. Indeed, at a [geometric point](stacks:03PO) every linear factor is nonzero, and
hence so is their product. Therefore the sections define the stated morphism over any
$S$, and the construction commutes with base change.

For example, on the chart $F_0\ne0$ of the target, whose preimage is the
chart where every $x_i$ is invertible, the coordinates $c_j=F_j/F_0$ pull
back to the elementary symmetric polynomials in the $w_i=y_i/x_i$, as in
the classical description of $\mathbf A^n$ as the quotient of
$\mathbf A^n$ by the symmetric group.

Finiteness of $\sigma_n$ follows from properness and finiteness of
the fibres. Since the source is [proper](stacks:01W1) over $S$ and the target is [separated](stacks:01KK) over
$S$, the morphism $\sigma_n$ is [proper](stacks:01W1). For the fibres, recall that over an [algebraically closed](stacks:09GQ)
field, a nonzero binary form of degree $n$ is a product of $n$ linear
forms $x_iT+y_iU$, and these are unique up to order and up to
multiplying each by a nonzero constant. Here a factor with $x_i=0$ is a
multiple of $U$ and corresponds to the point $[0:1]$. In other words, the form determines the multiset of
points $[x_i:y_i]\in\mathbf P^1$. Hence every geometric fibre of
$\sigma_n$ is nonempty, and $\sigma_n$ is surjective. Moreover, each geometric
fibre has at most $n!$ [geometric points](stacks:03PO), namely the orderings of this
multiset. Since a [scheme](stacks:01IJ) [of finite type](stacks:01T1) over a field with finitely many
[geometric points](stacks:03PO) is zero dimensional, $\sigma_n$ is [quasi-finite](stacks:01TD), and a
[proper](stacks:01W1) [quasi-finite](stacks:01TD) morphism is [finite](stacks:01WH) [Stacks, [02LS](https://stacks.math.columbia.edu/tag/02LS)].
