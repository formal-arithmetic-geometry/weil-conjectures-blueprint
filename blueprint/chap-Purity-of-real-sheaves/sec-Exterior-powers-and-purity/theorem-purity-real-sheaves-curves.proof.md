+++
kind = "proof"
of = "theorem-purity-real-sheaves-curves"
order = 1170
uses = ["proposition-sp-unique-adjoint", "lemma-filtrations-spectra", "proposition-lattices-representations-normal-scheme", "corollary-determinant-weights", "proposition-determinant-weights-tensor-operations", "lemma-degree-zero-top-cohomology", "proposition-bound-largest-determinant-weight"]
+++
We group the constituents by [determinant weight](@definition-determinant-weight) and
place each group, tensored with the determinants of the groups of
larger weight, in an exterior power where it carries the largest
[determinant weight](@definition-determinant-weight). There Proposition [proposition-bound-largest-determinant-weight] bounds the
eigenvalues of the group by its own [determinant weight](@definition-determinant-weight), and the same
argument applied to the dual gives the reverse bound.

Let $\mathcal G$ be an $\iota$-[real](@definition-real-sheaves) [lisse](@definition-lisse-sheaves) [Weil sheaf](@definition-weil-structure) on the curve. We
first prove the assertion when the curve is [affine](stacks:01HW). There, replacing
$\mathcal G$ by its semisimplification changes neither its local characteristic
polynomials nor its irreducible constituents, and it keeps the sheaf
[real](@definition-real-sheaves), so we may assume that $\mathcal G$ is semisimple and write

$$
\mathcal G=\bigoplus_{i=1}^t\mathcal G_i,
\qquad \gamma_1>\cdots>\gamma_t,
\qquad r_i=\operatorname{rank}\mathcal G_i,
$$

where $\mathcal G_i$ is the sum of the irreducible constituents with
[determinant weight](@definition-determinant-weight) $\gamma_i$.

Fix $i$, and let us find the exterior power in which $\mathcal G_i$,
together with the determinants of $\mathcal G_1,\dots,\mathcal G_{i-1}$,
carries the largest [determinant weight](@definition-determinant-weight). To this end set $m=\sum_{j<i}r_j$, and put
$B=\sum_{j<i}r_j\gamma_j$.  By
Proposition [proposition-determinant-weights-tensor-operations](2), the largest [determinant weight](@definition-determinant-weight) of a
constituent of $\bigwedge^{m+1}\mathcal G$ is $B+\gamma_i$.  Indeed,
it is obtained by taking $n_j=r_j$ for every $j<i$ and $n_i=1$, and
every other choice gives a smaller sum, because the $\gamma_j$ are
strictly decreasing.  Moreover, exterior powers of a [real](@definition-real-sheaves) sheaf are [real](@definition-real-sheaves). Indeed,
their eigenvalues are the products of eigenvalues with distinct
indices, and complex conjugation permutes this multiset.  Hence
Proposition [proposition-bound-largest-determinant-weight] applies to $\bigwedge^{m+1}\mathcal G$.

The eigenvalues of $\mathcal G_i$ appear in
$\bigwedge^{m+1}\mathcal G$ not by themselves but multiplied by the
eigenvalues of the determinants of the groups of larger weight, and those
eigenvalues are known.
To make this precise, let $x$ be a closed point of the curve and $\alpha$ an eigenvalue of
[$\operatorname{Frob}_x$](@theorem-trace-formula-euler-product) on $(\mathcal G_i)_{\bar x}$.
The decomposition of the exterior power of a direct sum shows that
$\bigwedge^{m+1}\mathcal G$ contains the summand

$$
(\det\mathcal G_1\otimes\cdots\otimes\det\mathcal G_{i-1})
\otimes\mathcal G_i.
$$

If $\beta_j$ is the eigenvalue of [$\operatorname{Frob}_x$](@theorem-trace-formula-euler-product) on
$(\det\mathcal G_j)_{\bar x}$, then the product $\alpha\beta_1\cdots\beta_{i-1}$ is
an eigenvalue of [$\operatorname{Frob}_x$](@theorem-trace-formula-euler-product) on the stalk of this summand
at $\bar x$. Since $\det\mathcal G_j$ is [pure](@definition-weights) of weight $r_j\gamma_j$, we have
$|\iota(\beta_1\cdots\beta_{i-1})|^2=q_x^B$. Now
Proposition [proposition-bound-largest-determinant-weight] gives

$$
|\iota(\alpha)|^2q_x^B\le q_x^{B+\gamma_i},
\qquad |\iota(\alpha)|^2\le q_x^{\gamma_i}.
$$

For the reverse bound, note that the dual $\mathcal G^\vee$ is [real](@definition-real-sheaves) as well, with [determinant weights](@definition-determinant-weight)
$-\gamma_t>\cdots>-\gamma_1$. Applying the same argument to the
summand $\mathcal G_i^\vee$, we get
$|\iota(\alpha^{-1})|^2\le q_x^{-\gamma_i}$, and hence
$|\iota(\alpha)|^2=q_x^{\gamma_i}$. Since every
irreducible constituent of $\mathcal G$ is a summand of exactly one
$\mathcal G_i$, this proves the theorem on an [affine](stacks:01HW) curve.

On an arbitrary curve we restrict to an [affine](stacks:01HW) neighbourhood of a
given closed point $x$, which suffices because purity is a condition at
each closed point. It remains to check that the restriction changes neither the
constituents nor their [determinant weights](@definition-determinant-weight).
The neighbourhood is a nonempty [open subscheme](stacks:01IO) of a [smooth](stacks:01V5) geometrically
integral curve, so it is [geometrically connected](stacks:0362), and restriction to it preserves
irreducibility. Indeed, a [connected](stacks:004S) [finite](stacks:01WH) [étale](stacks:02GI) cover of a [normal](stacks:033I) [connected](stacks:004S)
curve is [integral](stacks:01OK), and hence remains [connected](stacks:004S) after restriction to a dense
open. So the maps of geometric and of arithmetic [fundamental groups](stacks:0BNC) are
surjective, and since restriction preserves the degree map, the map of Weil groups
is surjective too. Hence a subspace of the fibre is stable on the open
if and only if it is stable on the curve.

The restriction of a [real](@definition-real-sheaves) sheaf is [real](@definition-real-sheaves), and by
Corollary [corollary-rank-one-weights] the determinant keeps its
weight. The affine case therefore applies at $x$, and since $x$ was
arbitrary, we obtain purity on the whole curve. Finally, the sheaf is [mixed](@definition-weights)
because a composition series is a finite filtration with [pure](@definition-weights) quotients.
