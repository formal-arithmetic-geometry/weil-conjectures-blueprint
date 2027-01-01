+++
kind = "proof"
of = "theorem-verdier-s-theorem-specialization-zero"
order = 1645
uses = ["lemma-inverse-image-tensor-product", "proposition-construction-independence-rf-shriek", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "definition-admissible-blow-up", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection", "lemma-base-change-cone-x-z", "lemma-vanishing-generic-points-principal-divisor"]
+++
The main step is that $C_{X,Z}(L)=0$ for every $L\in
D^b_c(X_{\acute et},A)$, which the last paragraph transports to
[$D^b_{\mathrm{ctf}}$](@definition-constructible-sheaves).  We need the vanishing for all bounded constructible
complexes, because the cokernels $j_!G'$ in the dimension shifting of
Lemma [lemma-vanishing-generic-points-principal-divisor] may have infinite [Tor dimension](stacks:08FZ).

By Lemma [lemma-base-change-cone-x-z], we may replace $L$ by $j_!j^*L$
and so assume that $i^*L=0$.  We may then
replace $X$ by its [blow-up](stacks:01OG) $\pi:X'=\operatorname{Bl}_ZX\to X$ along $Z$.
The reason is that a complex that vanishes on the centre is recovered
from its pullback to the [blow-up](stacks:01OG), that is, the unit
$L\to R\pi_*\pi^*L$ is an isomorphism. Indeed, away from $Z$ this holds because
$\pi$ is an isomorphism there, and on $Z$ it holds because [proper base
change](@theorem-results-from-etale-theory) identifies the target with the cohomology of a fibre with zero
coefficients.  Using this, the base change isomorphism for [proper](stacks:01W1) maps gives
$C_{X,Z}(L)\simeq C_{X,Z}(R\pi_*\pi^*L)\simeq R\pi_{Z*}C_{X',\pi^{-1}Z}(\pi^*L)$,
and it suffices to treat the pair $(X',\pi^{-1}Z)$.  Since the pullback
of the ideal is invertible on the [blow-up](stacks:01OG), we are reduced to the case of a Cartier divisor.

To have linear projections available, we move the pair into affine space.
By the base change isomorphism for
[open immersions](stacks:01IO) the assertion is local, so we may assume that $X$ is [affine](stacks:01HW) and
$Z=V(h)$ for a function $h$.  Choosing algebra generators for
$\mathcal O(X)$ and appending $h$ as the last coordinate gives a
[closed immersion](stacks:01IO)

$$
\iota:X\hookrightarrow\mathbf A^n,\qquad
Z=\iota^{-1}(\mathbf A^{n-1}\times\{0\})
$$

schematically.  The base change isomorphism for [proper](stacks:01W1) maps identifies $R\iota_{Z*}C_{X,Z}(L)$
with $C_{\mathbf A^n,\mathbf A^{n-1}\times\{0\}}(R\iota_*L)$, and since direct
image along a [closed immersion](stacks:01IO) is conservative, it suffices to
treat the pair $(\mathbf A^n,\mathbf A^{n-1}\times\{0\})$. This is a
principal divisor in a [normal](stacks:033I) [scheme](stacks:01IJ), so
Lemma [lemma-vanishing-generic-points-principal-divisor] applies to it.

We argue by induction on $n\geq1$, again assuming that $L|_Z=0$.
By Lemma [lemma-vanishing-generic-points-principal-divisor], the closure $Y$ of the
support of $C_{X,Z}(L)$ is a proper closed subset of the hyperplane
$Z$; for $n=1$ it is empty, and the assertion follows.  For $n>1$,
choose a line $\lambda$ in the vector space $Z$ such that the linear
projection

$$
q:X\longrightarrow X'=X/\lambda\simeq\mathbf A^{n-1}
$$

is [finite](stacks:01WH) on $Y$.  Such a line exists: if the projective point
$\mathbf P(\lambda)$ lies outside the part at infinity of the projective
closure of $Y$ in $\mathbf P(Z\oplus k)$, the usual proof of linear
Noether normalization shows that the projection is [finite](stacks:01WH) on $Y$.
Set $Z'=Z/\lambda$, a coordinate hyperplane in $X'$, and compactify
the $\lambda$-direction:

$$
\bar q:\bar X=\mathbf P^1\times X'\longrightarrow X',\qquad
\bar Z=\bar q^{-1}(Z'),\qquad
v:X\hookrightarrow\bar X,\qquad \bar L=v_!L.
$$

Let $\bar q_Z:\bar Z\to Z'$ be the restriction of $\bar q$.
By the base change isomorphism for [proper](stacks:01W1) maps and the induction hypothesis,

$$
R\bar q_{Z*}C_{\bar X,\bar Z}(\bar L)
\simeq C_{X',Z'}(R\bar q_*\bar L)=0.
$$

Since the cone commutes with restriction to the [open subscheme](stacks:01IO) $X$ of
$\bar X$, the complex $C_{\bar X,\bar Z}(\bar L)$ is supported on
$Y\cup(\bar Z\setminus Z)$.  This is a closed subset [finite](stacks:01WH) over
$Z'$. Indeed, $Y$ is [finite](stacks:01WH) over $Z'$ and therefore remains closed in
$\bar Z$, and $\bar Z\setminus Z$ is the section at infinity of
$\bar Z\to Z'$. As in Lemma [lemma-nearby-cycles-constant-family],
direct image along a [finite](stacks:01WH) map is conservative on complexes with this
support. Hence $C_{\bar X,\bar Z}(\bar L)=0$, and restriction to $X$
gives $C_{X,Z}(L)=0$ on the [étale site](stacks:021B).

By the [comparison for finite coefficients](@theorem-comparison-constructible-sheaves), $K$ and its maps
descend to the classical étale constructible category, where
$C_{X,Z}$ vanishes.  The comparison is exact and
fully faithful, and it identifies pullback, proper direct image and
their adjunction units, so the étale map
(E.1) corresponds to the map in the statement,
which is therefore an isomorphism.
