+++
kind = "proof"
of = "proposition-multiplication-n"
order = 1507
uses = ["lemma-acyclic-resolutions", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open", "lemma-abelian-variety-commutative", "lemma-symmetric-ample-sheaf", "proposition-pullback-multiplication-n", "definition-relative-picard-functor", "theorem-riemann-roch-coherent-serre-duality", "lemma-connected-components-images-homomorphisms"]
+++
We use the isomorphism $[n]^*\mathcal N\simeq\mathcal N^{\otimes n^2}$
twice: on curves in the fibres of [$[n]$](@definition-abelian-variety) it shows that [$[n]$](@definition-abelian-variety) is [finite](stacks:01WH),
and in Euler characteristics it computes the degree. In between, translation invariance shows that all fibres have the same length, which
makes [$[n]$](@definition-abelian-variety) finite locally free. Finally, whether [$[n]$](@definition-abelian-variety) is [étale](stacks:02GI) is decided by its differential.

Since finiteness, flatness and the degree may be checked after base
change to an [algebraic closure](stacks:09GS), we may assume that $k$ is
[algebraically closed](stacks:09GQ). Choose a [symmetric](@definition-abelian-variety) [ample](stacks:01PS) $\mathcal N$
(Lemma [lemma-symmetric-ample-sheaf]); then
$[n]^*\mathcal N\simeq\mathcal N^{\otimes n^2}$ by
Proposition [proposition-pullback-multiplication-n]. If a fibre of [$[n]$](@definition-abelian-variety) had positive
dimension, it would contain a [proper](stacks:01W1) [integral](stacks:01OK) curve. Since [$[n]$](@definition-abelian-variety) maps
that curve to a point, the restriction of
$[n]^*\mathcal N$ to it is trivial, whereas the restriction of
$\mathcal N^{\otimes n^2}$ has positive degree. Hence every fibre has
dimension zero, and since [$[n]$](@definition-abelian-variety) is [proper](stacks:01W1), it is [finite](stacks:01WH). Its image is a
closed subset of dimension $g$, hence equal to the [integral](stacks:01OK) [variety](stacks:020D) $A$
(Lemma [lemma-abelian-variety-commutative]).
After base change to an [algebraic closure](stacks:09GS) of its [residue field](stacks:07BI), every
fibre of [$[n]$](@definition-abelian-variety) becomes a translate of [$A[n]$](@definition-abelian-variety). Indeed, if $y=nx_0$, then
translation by $x_0$ carries $A[n]=[n]^{-1}(0)$ isomorphically onto
$[n]^{-1}(y)$, because [$[n]$](@definition-abelian-variety) is a homomorphism. Hence all fibres have the
same degree $r=\dim_k\Gamma(A[n],\mathcal O_{A[n]})$.

To get flatness from the constancy of the fibre degree, we use the
following general fact. A [finite](stacks:01WH) morphism $f$ to a [reduced](stacks:01J0) [Noetherian](stacks:01OV)
[scheme](stacks:01IJ) whose fibres all have degree $r$ is finite locally free of rank
$r$. Indeed, near any point Nakayama's lemma gives a surjection
$\mathcal O^{\oplus r}\to f_*\mathcal O$, since the fibre at that point
has dimension $r$. This surjection is an isomorphism at each [generic
point](stacks:004X), where the [local ring](stacks:07BI) is a field and both sides are vector
spaces of dimension $r$. Hence on an [affine](stacks:01HW) open every coordinate of a
section of its kernel lies in all minimal primes, and is therefore zero
because the ring is reduced. Since $A$ is [smooth](stacks:01V5), hence
[reduced](stacks:01J0), [$[n]$](@definition-abelian-variety) is finite locally free.

Recall that for a locally free sheaf $\mathcal E$ of rank $r$ on $A$,
the function $m\mapsto\chi(A,\mathcal E\otimes\mathcal N^{\otimes m})$
is a polynomial of degree $g$ with leading coefficient
$r\deg_{\mathcal N}(A)/g!$. Here
$\deg_{\mathcal N}(A)=(\mathcal N^g)$ is the degree of $A$ with respect
to $\mathcal N$, a positive integer because $\mathcal N$ is [ample](stacks:01PS). We
compare the coefficients of $m^g$ in two expressions for
$\chi(A,[n]^*\mathcal N^{\otimes m})$. Since [$[n]$](@definition-abelian-variety) is [finite](stacks:01WH), this
Euler characteristic equals
$\chi(A,[n]_*[n]^*\mathcal N^{\otimes m})$, which by the projection
formula is $\chi(A,\mathcal N^{\otimes m}\otimes[n]_*\mathcal O_A)$.
As $[n]_*\mathcal O_A$ is locally free of rank $\deg[n]$, the
coefficient is $\deg[n]\deg_{\mathcal N}(A)/g!$. Since
$[n]^*\mathcal N^{\otimes m}\simeq\mathcal N^{\otimes n^2m}$, it is also
$n^{2g}\deg_{\mathcal N}(A)/g!$. Hence

$$
\deg[n]\,\deg_{\mathcal N}(A)
=n^{2g}\deg_{\mathcal N}(A).
$$

Since $\deg_{\mathcal N}(A)>0$, we conclude that $\deg[n]=n^{2g}$; compare [Stacks, [0BFG](https://stacks.math.columbia.edu/tag/0BFG)].
It remains to treat étaleness. The differential of the group law at
$(0,0)$ is addition of tangent vectors. By induction, the differential
of [$[n]$](@definition-abelian-variety) at the identity is $n\operatorname{id}$. Since [$[n]$](@definition-abelian-variety) commutes
with translations, the same holds at every point. If $n$ is invertible,
[$[n]$](@definition-abelian-variety) is therefore [étale](stacks:02GI). Base change along the identity section
gives the assertion for [$A[n]$](@definition-abelian-variety).
