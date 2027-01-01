+++
kind = "proof"
of = "lemma-vanishing-generic-points-principal-divisor"
order = 1642
uses = ["proposition-etale-implications", "proposition-pro-etale-coverings", "definition-w-local-w-strictly-local", "proposition-w-local-components", "lemma-extremally-disconnected-covers", "proposition-splitting-ind-etale-covers", "theorem-existence-contractible-covers", "theorem-pro-etale-refinements-weakly-etale", "proposition-pro-etale-affines-form-basis", "lemma-w-contractible-affines-projective", "theorem-enough-affine-weakly-contractible-objects", "definition-weak-contractibility", "corollary-evaluation-weakly-contractible-objects", "proposition-exact-products", "corollary-continuity-cohomology", "proposition-comparison-morphism-inverse-image", "theorem-classical-sheaves-essential-image", "lemma-acyclicity-pulled-back-injectives", "theorem-bounded-below-cohomology-comparison", "theorem-comparison-direct-images", "lemma-comparison-direct-images-compatibilities", "proposition-comparison-immersions", "proposition-locally-constant-sheaves-finite-presentation", "proposition-pro-etale-site-separably-closed", "lemma-comparison-completed-coefficients", "lemma-reduction-derived-nakayama", "lemma-descent-finite-coefficient-field", "proposition-inverting-ell", "definition-pro-etale-base-change-map", "theorem-comparison-over-henselian-pair-degree", "lemma-acyclic-resolutions", "lemma-finiteness-small-etale-topoi", "proposition-proper-direct-image-constructible-complexes", "proposition-comparison-etale-derived-category", "lemma-inverse-image-tensor-product", "proposition-construction-independence-rf-shriek", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "definition-change-of-coefficients-maps", "lemma-extension-scalars-preserves-dctf", "lemma-change-coefficients-direct-image", "theorem-smooth-base-change-all-admissible", "proposition-sp-unique-adjoint", "lemma-covers-degree-prime-to-ell", "lemma-schematic-closure-uniqueness", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection", "lemma-nearby-cycles-constant-family", "lemma-base-change-cone-x-z"]
+++
For a [constant sheaf](stacks:093Q) extended by zero, a [smooth](stacks:01V5) map
$X\to\mathbf A^1$ near the [generic point](stacks:004X) reduces the claim to
Lemma [lemma-case-z-v-x-m]. Near the [generic point](stacks:004X), a general sheaf
is $j_!G$ with $G$ [locally constant](stacks:093Q). After a [finite](stacks:01WH) [étale](stacks:02GI) cover, $G$
becomes constant, while the cokernel of the unit of the cover is again of
the form $j_!G'$. Passing to this cokernel shifts the cohomological
degree by one, so an induction on the degree proves the claim for all
$G$ at once.

Since the question is local at a [generic point](stacks:004X) $\zeta$ of $Z$, we may
discard the other [irreducible components](stacks:004V) of $X$ and $Z$.  Consider first
$L=j_!M_U$, where $U=X\setminus Z$ and $M$ is a finite $A$-module.
Since $X$ is [normal](stacks:033I), it is regular in [codimension](stacks:02I3) one.  After shrinking
around $\zeta$, both $X$ and $Z_{\mathrm{red}}$ are [smooth](stacks:01V5) over $k$,
and a local equation $h$ of $Z_{\mathrm{red}}$ defines a [smooth](stacks:01V5) map
$h:X\to\mathbf A^1$.  The [local ring](stacks:07BI) $\mathcal O_{X,\zeta}$ is a
[discrete valuation ring](stacks:00IE) with [uniformizer](stacks:09DZ) $h$, so a local equation $g$
of $Z$ can be written $g=wh^m$ with $m\geq1$ and $w$ a unit of
$\mathcal O_{X,\zeta}$.  The function $w$ is regular and invertible on a
neighbourhood of $\zeta$, and there the ideal of $Z$ is $(h^m)$, that
is, $Z=h^{-1}(V(x^m))$ schematically.  By the base change isomorphism
for [smooth](stacks:01V5) maps and Lemma [lemma-case-z-v-x-m], we see that $C_{X,Z}(M_X)=0$
there, and the last assertion of Lemma [lemma-base-change-cone-x-z]
yields the same vanishing for $j_!M_U$.

For general $L$, truncation triangles reduce us to a
constructible sheaf $F$ with $F|_Z=0$.  Shrinking around $\zeta$, we may
assume that $F=j_!G$ for a [finite locally constant](stacks:093Q) sheaf $G$ on $U$,
since the closure in $X$ of the locus in $U$ where $F$ is not
[locally constant](stacks:093Q) cannot contain a [generic point](stacks:004X) of the divisor $Z$.
We prove by induction on $r$, simultaneously for all such normal
pairs and all $G$, that $H^r(C_{X,Z}(j_!G))$ vanishes generically.
As nearby cycles are left $t$-exact and $i^*j_!G=0$, we have

$$
C_{X,Z}(j_!G)=
z^*\operatorname{Sp}_{X,Z}(j_!G)[1]\in D^{\geq-1}.
$$

Therefore the statement holds for every $r<-1$, which starts the induction.

For the induction step, we compare $F=j_!G$ with a sheaf to which the
first part of the proof applies. To construct it, choose a [finite](stacks:01WH) [étale](stacks:02GI) surjection $f_U:U'\to U$ trivializing $G$,
and let $f:X'\to X$ be the [normalization](stacks:035N) of $X$ in $U'$; it
is [finite](stacks:01WH) since $X$ is [excellent](stacks:07QT), and $X'$ is [normal](stacks:033I).  With
$Z'=f^{-1}Z$ and $j':U'\hookrightarrow X'$,
the sheaf $f^*F=j'_!f_U^*G$ is $j'_!$ of a sheaf that is constant on
each component of $U'$, and $Z'$ is a principal divisor in the [normal](stacks:033I)
[scheme](stacks:01IJ) $X'$. Since $f$ is [finite](stacks:01WH), the points of $Z'$ over a [generic
point](stacks:004X) of $Z$ are [generic points](stacks:004X) of $Z'$, so the first part of the
proof, applied to $(X',Z')$, and the base change isomorphism for [proper](stacks:01W1) maps show that
$C_{X,Z}(f_*f^*F)$ vanishes generically on $Z$.

On a geometric stalk, the unit of the [finite](stacks:01WH) [étale](stacks:02GI) cover is the
diagonal inclusion into a nonempty finite product, so it is injective
and there is a short exact sequence

$$
0\longrightarrow F\longrightarrow f_*f^*F
\longrightarrow j_!G'\longrightarrow0,
$$

where $G'$ is again [finite locally constant](stacks:093Q) on $U$.  Applying $C_{X,Z}$
and taking the long exact sequence at a [generic point](stacks:004X) where the middle
term vanishes, we find

$$
H^r(C_{X,Z}(F))\simeq
H^{r-1}(C_{X,Z}(j_!G')).
$$

By the induction hypothesis, the right side vanishes.
