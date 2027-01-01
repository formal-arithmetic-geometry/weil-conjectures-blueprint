+++
kind = "proof"
of = "proposition-base-change-larger-algebraically-closed"
order = 690
uses = ["definition-ind-etale-pro-etale-weakly", "proposition-etale-implications", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "proposition-comparison-morphism-inverse-image", "lemma-cohomology-modules-underlying-abelian", "lemma-acyclic-resolutions", "theorem-cohomology-curves", "lemma-finiteness-small-etale-topoi", "lemma-proper-smooth-model", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open", "definition-relative-picard-functor", "theorem-riemann-roch-coherent-serre-duality", "corollary-serre-duality-field-extension", "theorem-picard-scheme-jacobian-over-separably", "corollary-torsion-jacobian-field-extension", "lemma-cohomology-multiplicative-group", "proposition-cohomology-smooth-affine-curve", "proposition-p-torsion-smooth-proper-curve", "lemma-finite-morphisms-cohomology"]
+++
We describe $R^qh_*$ as a sheafification and show that each local class
dies after a suitable [étale](stacks:02GI) covering. In degrees at least two this is
the [cohomological dimension](@definition-cohomological-dimension) of [affine](stacks:01HW) curves. In degree one we first
descend the class to $C_L$, then trivialize it on a [finite](stacks:01WH) [étale](stacks:02GI) Galois
cover of $C_L$, and finally extend this cover over $C$.

*Step 1: reduction to local classes.* We may work on the [étale
site](stacks:021B), because $h$ is qcqs and direct images can be compared
(Theorem [theorem-comparison-direct-images]). There, [Stacks, [03Q8](https://stacks.math.columbia.edu/tag/03Q8)]
identifies $R^qh_*\underline{\mathbf Z/m}$ with the
sheafification of the presheaf

$$
U\longmapsto H^q(U\times_S\operatorname{Spec}\Omega,
\mathbf Z/m),
\qquad U\to C\text{ \'etale},
$$

so we must show that every such class vanishes on an [étale](stacks:02GI) covering
of $U$.

*Step 2: degrees $q\geq2$.* In these degrees the groups themselves
vanish for [affine](stacks:01HW) $U$, which we may assume because the question is local
on $U$. Indeed, $U_\Omega$ is then [affine](stacks:01HW) and [étale](stacks:02GI) over $C_\Omega$.
Hence it is empty or a finite disjoint union of [smooth](stacks:01V5) [affine](stacks:01HW) curves over
the [algebraically closed](stacks:09GQ) field $\Omega$, and $(C_2)$ of
Theorem [theorem-cohomology-curves] kills its cohomology in
degrees $q\geq2$.

*Step 3: a section and [connected](stacks:004S) fibres.* From now on $q=1$. The
extension theorem we want to use requires a section and [geometrically
connected](stacks:0362) fibres. The map $U\to S$ need not have them, but we may arrange
them locally. By [Stacks, [0EY4](https://stacks.math.columbia.edu/tag/0EY4)], after an [étale](stacks:02GI) covering of $U$ the map
$U\to S$ factors as $U\to V\to S$ with $U$ and $V$ [affine](stacks:01HW), $V\to S$ [étale](stacks:02GI),
and $U\to V$ [smooth](stacks:01V5) with [geometrically connected](stacks:0362) fibres and a section.
Moreover, the [separated](stacks:01KK) [étale](stacks:02GI) map $V\to S$ is a finite disjoint union of
[open immersions](stacks:01IO) [Stacks, [09Z9](https://stacks.math.columbia.edu/tag/09Z9)], because $S$ is [normal](stacks:033I) and [integral](stacks:01OK) with
separably closed [function field](stacks:01RW). As we only have to kill classes on
$U_\Omega$, we may therefore replace $S$ by one of these opens and $C$ by
the part of $U$ over it, which does not change the fraction field $L$.
Afterwards there
is a section $s:S\to C$ and the fibres are [geometrically connected](stacks:0362).

*Step 4: descent to $C_L$ and a trivializing cover.* Let
$\xi\in H^1(C_\Omega,\mathbf Z/m)$. It is the pullback of a unique class
$\xi_L\in H^1(C_L,\mathbf Z/m)$, because the pullback
$H^1(C_L,\mathbf Z/m)\to H^1(C_\Omega,\mathbf Z/m)$ is an isomorphism by
$(C_6)$ of Theorem [theorem-cohomology-curves], applied to the [affine](stacks:01HW)
curve $C_L$ as in [Stacks, [03SC](https://stacks.math.columbia.edu/tag/03SC)]; this step uses that $m$ is prime to the
characteristic. Next, the classification of $H^1$ by [torsors](stacks:03AH) [Stacks, [03AJ](https://stacks.math.columbia.edu/tag/03AJ)] and
Lemma [lemma-torsors-under-classical-groups] show that $\xi_L$ is the
class of a [finite](stacks:01WH) [étale](stacks:02GI) $\mathbf Z/m$-[torsor](stacks:03AH) $P\to C_L$. Choose a
[connected component](stacks:004S) $Z$ of $P$ and let $G\subseteq\mathbf Z/m$ be its
stabilizer. As the curve $C_L$ is [connected](stacks:004S), $Z\to C_L$ is a [finite](stacks:01WH)
[étale](stacks:02GI) Galois cover with group $G$. The class $\xi_L$ vanishes on $Z$,
because the pullback of $P$ to $Z$ has the diagonal section.

*Step 5: extending the cover over $C$.* We use the extension theorem
for generic Galois covers [Stacks, [0EZJ](https://stacks.math.columbia.edu/tag/0EZJ)]: let $S$ be
[integral](stacks:01OK), [normal](stacks:033I) and qcqs with [generic point](stacks:004X) $\eta$, and let $C\to S$
be qcqs and [smooth](stacks:01V5) with [geometrically connected](stacks:0362) fibres and a section
$s$. If $Z\to C_\eta$ is a [finite](stacks:01WH) [étale](stacks:02GI) Galois cover with group
$G$ of order invertible on $S$, and $Z$ has a $\kappa(\eta)$-rational point
over $s(\eta)$, then $Z$ extends to a [finite](stacks:01WH) [étale](stacks:02GI) Galois cover
$\widetilde Z\to C$ with group $G$. The idea is that a cover of order
prime to the residue characteristics ramifies only tamely, and splitting over the section then rules out ramification
along the [irreducible](stacks:004V) special fibres, and at points of [codimension](stacks:02I3) at least two
the cover extends by purity of the branch locus.

The hypotheses hold with $C_\eta=C_L$. Indeed, the order $|G|$ divides $m$
and is therefore invertible on $S$. Moreover, the fibre of $Z$ over
$s(\eta)$ is nonempty, as $Z\to C_L$ is [finite](stacks:01WH) [étale](stacks:02GI) and surjective, and
it has an $L$-rational point because $L$ is [algebraically closed](stacks:09GQ). So
$\widetilde Z$ exists.

We check that $\widetilde Z\to C$ is an [étale](stacks:02GI) covering, that is, that it
is surjective. The [scheme](stacks:01IJ) $C$ is [connected](stacks:004S), since $C\to S$ is open and
surjective with [connected](stacks:004S) fibres over a [connected](stacks:004S) base. Hence
the image of $\widetilde Z$ in $C$, which is open and closed and contains the
generic fibre, is all of $C$. Finally, $\xi$ dies on this covering. Indeed,
$\widetilde Z\times_C C_\Omega=Z\times_{C_L}C_\Omega$, so the pullback of
$\xi$ to $\widetilde Z\times_CC_\Omega$ is the pullback of $\xi_L|_Z=0$.
