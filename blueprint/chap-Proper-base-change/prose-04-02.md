+++
id = "prose-04-02"
kind = "hidden"
title = "Proper base change (2)"
order = 308
+++
For a proper map $f:X\to Y$ of locally compact Hausdorff spaces the answer
is yes. Indeed, the sets $f^{-1}(V)$, for $V$ a neighbourhood of $y$, form a basis
of neighbourhoods of the compact fibre, and the cohomology of a compact
subset is the colimit of the cohomology of its neighbourhoods.

In the étale topology, however, the stalk of $R^qf_*F$ at a [geometric point](stacks:03PO)
$\bar y$ is the cohomology of $X\times_YY_{(\bar y)}$, where
$Y_{(\bar y)}$ is the spectrum of the [strict henselization](stacks:04GQ) of $Y$ at
$\bar y$. This [scheme](stacks:01IJ) is much larger than the fibre $X_{\bar y}$. For
instance, if $f$ is the identity of a curve and $\bar y$ lies over a
closed point, then it is the spectrum of a [strictly henselian](stacks:04GF) [local ring](stacks:07BI)
of dimension one, not a point.

Properness cannot be dropped. For example, let $j:\mathbf G_m\hookrightarrow\mathbf A^1$
be the inclusion, $i:\{0\}\hookrightarrow\mathbf A^1$ the origin, and $A$
the [constant sheaf](stacks:093Q) on $\mathbf G_m$ with value a nonzero finite abelian
group. Then the sheaf $i^*j_*A$ is nonzero, while the base change of
$\mathbf G_m$ to the origin is empty.

For [proper](stacks:01W1) $f$, nevertheless, the answer is yes. More generally, pulling a [proper](stacks:01W1)
family back to a new base and taking its cohomology can be done in either
order. Precisely, for a cartesian square with $f$ [proper](stacks:01W1), $g:Y'\to Y$ arbitrary and
$X'=X\times_YY'$, the base change map

$$
g^*Rf_*K\longrightarrow Rf'_*g'^*K
$$

is an isomorphism for every bounded below [classical](@definition-classical-pro-etale-sheaves) complex $K$ with
torsion cohomology sheaves (Theorem [theorem-proper-base-change-classical-pro]).
In particular, taking for $g$ a [geometric point](stacks:03PO) gives the stalk formula
(Corollary [corollary-cohomology-geometric-fibres]). The theorem is due to
Artin [sga4, XII–XIII], and unlike smooth base change
(Chapter [chap-Smooth-base-change]), it holds for torsion of every
order, including torsion divisible by the residue characteristics.

The content of the theorem is already visible in degree zero, where it is
a statement about connectedness. Indeed, sections of the [constant sheaf](stacks:093Q) $\{0,1\}$
are open and closed subsets, and for a [proper](stacks:01W1) [scheme](stacks:01IJ) over a [henselian](stacks:04GF)
[local ring](stacks:07BI), the open and closed subsets correspond to those of the closed
fibre. When $X$ is [finite](stacks:01WH) over a [henselian](stacks:04GF) [local ring](stacks:07BI) $R$, this says
that idempotents of the finite $R$-algebra lift from its reduction
modulo the maximal ideal, which is one form of Hensel's lemma.
Theorem [theorem-comparison-over-henselian-pair-degree] extends the
statement to sections of every étale sheaf of sets. Higher degrees
then reduce to degree zero and the projective line, and from $\mathbf P^1$ the
general case follows by formal steps, through $(\mathbf P^1)^n$,
$\mathbf P^n$ and [Chow's lemma](@theorem-chow-s-lemma-projective-form)
(Proposition [proposition-proper-base-change-etale-site]).

We make these calculations on the [étale site](stacks:021B), where the classical
tools are available, and transport them to
[classical](@definition-classical-pro-etale-sheaves) complexes on the [pro-étale site](@definition-small-pro-etale-site) by the comparison
theorems of Chapter [chap-The-pro-etale-site]. For $\mathcal O_E$ we pass
to the limit over the reductions modulo $\pi_E^n$
(Proposition [proposition-proper-base-change-complete-integral]). Since pullback need not
preserve [derived completeness](@definition-derived-adic-completeness), at this stage the statement for
$\mathcal O_E$ involves the completed inverse image. Once we know that
$Rp_*$ preserves [constructibility](@definition-constructible-sheaves)
(Proposition [proposition-proper-direct-image-constructible-complexes]), however, the completion is
unnecessary, and we obtain the ordinary base change isomorphism on
[$D^b_{\mathrm{ctf}}$](@definition-constructible-sheaves) for every admissible coefficient ring.

We use [proper base change](@theorem-proper-base-change-classical-pro) three times later. First, it computes the stalks of
$Rf_!$ in the [trace formula](@theorem-grothendieck-lefschetz-trace-formula)
(Corollary [corollary-trace-functions-direct-image-compact]). Second, it makes
$Rf_!=Rp_*j_!$ independent of the compactification
(Proposition [proposition-construction-independence-rf-shriek]). Finally,
it bounds the [Tor amplitude](@definition-constructible-sheaves) of $Rp_*$ with finite coefficients
(Proposition [proposition-proper-direct-image-finite-coefficients]).
