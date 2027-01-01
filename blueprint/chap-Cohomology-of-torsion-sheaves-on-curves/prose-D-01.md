+++
id = "prose-D-01"
kind = "hidden"
title = "Cohomology of torsion sheaves on curves"
order = 1571
+++
The last step of [proper base change for $\mathbf P^1$](@proposition-proper-base-change-projective-line) compares the
cohomology of a curve over two separably closed fields, one inside the
other. [Smooth base change](@theorem-smooth-base-change-classical-torsion) needs the same comparison for [affine](stacks:01HW)
curves, with coefficients prime to the characteristic. Both
rest on Theorem [theorem-cohomology-curves], whose assertions we
recall. Let $k$ be [algebraically closed](stacks:09GQ), let $C$ be a [separated](stacks:01KK) [scheme](stacks:01IJ)
[of finite type](stacks:01T1) over $k$ with $\dim C\leq1$, and let $F$ be a [classical](@definition-classical-pro-etale-sheaves)
[torsion](@definition-torsion-sheaves) abelian sheaf on [$C_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site). Then:

- $(C_{1})$ $H^q(C,F)=0$ for $q>2$;
- $(C_{2})$ if $C$ is [affine](stacks:01HW), $H^q(C,F)=0$ for $q>1$;
- $(C_{3})$ if $\operatorname{char}k=p>0$ and $F$ is $p$-primary,
  $H^q(C,F)=0$ for $q>1$;
- $(C_{4})$ if $F$ is [constructible](@definition-constructible-sheaves) with finite stalks and prime to
  $\operatorname{char}k$, all $H^q(C,F)$ are finite;
- $(C_{5})$ if $C$ is [proper](stacks:01W1) and $F$ is [constructible](@definition-constructible-sheaves) with finite stalks,
  all $H^q(C,F)$ are finite;
- $(C_{6})$ if $k'/k$ is an extension of [algebraically closed](stacks:09GQ) fields and $F$
  is prime to $\operatorname{char}k$, the pullback maps
  $H^q(C,F)\to H^q(C_{k'},F|)$ are isomorphisms;
- $(C_{7})$ if $C$ is [proper](stacks:01W1), the maps in $(C_6)$ are isomorphisms for every
  [torsion](@definition-torsion-sheaves) $F$;
- $(C_{8})$ for any open $U\subseteq C$, restriction
  $H^2(C,F)\to H^2(U,F|_U)$ is surjective.

Over $\mathbf C$ the vanishing and finiteness assertions are statements
about a Riemann surface, which has the homotopy type of a CW complex of
dimension two, or of one if it is not compact.

In algebraic geometry we compute the groups. Let $C$ be a [smooth](stacks:01V5) [proper](stacks:01W1)
[connected](stacks:004S) curve of [genus](stacks:0BY7) $g$ and let $n$ be invertible in $k$. Three
ingredients compute the cohomology of $\mu_n$: the Kummer
sequence $0\to\mu_n\to\mathbf G_m\xrightarrow{n}\mathbf G_m\to0$, the
vanishing of $H^q(C,\mathbf G_m)$ for $q\geq2$, which is a consequence of
Tsen's theorem, and the [Jacobian](@theorem-picard-scheme-jacobian-over-separably) of Appendix [chap-The-Picard-scheme-of-a-curve]. They give

$$
H^0(C,\mu_n)=\mu_n(k),\qquad H^1(C,\mu_n)=J(C)[n](k)\simeq(\mathbf Z/n)^{2g},
\qquad H^2(C,\mu_n)=\mathbf Z/n
$$

(Proposition [proposition-smooth-proper-curves-torsion-prime]).
These groups do not change under extension of [algebraically closed](stacks:09GQ)
fields, because torsion points of an [abelian variety](@definition-abelian-variety) do not. For $\mathbf P^1$, which has $g=0$, the computation fixes the normalization of
the class of $\mathcal O(1)$ that
Remark [remark-twists-projective-line] provides for the proof of
[proper base change](@proposition-proper-base-change-projective-line). Removing a nonempty finite set of $r$ points kills
$H^2$ and raises the rank of $H^1$ to $2g+r-1$
(Proposition [proposition-cohomology-smooth-affine-curve]).

[Proper base change](@theorem-proper-base-change-classical-pro), however, is needed for all torsion coefficients,
including those divisible by the characteristic $p$, and there the
answer changes. On the affine line,
$H^1(\mathbf A^1_k,\mathbf F_p)=k[t]/\{h^p-h\}$ is infinite, and it grows
when $k$ is enlarged (Example [example-affine-line-characteristic-p]).
Indeed, the Artin–Schreier [torsors](stacks:03AH) $y^p-y=at$, for $a\in k$, have
pairwise distinct classes, and over a larger field $k'$ there are new ones
with $a\in k'\setminus k$. So for $p$-torsion coefficients, finiteness
and invariance under field extension hold only for [proper](stacks:01W1) curves. This is
why $(C_5)$ and $(C_7)$ of Theorem [theorem-cohomology-curves] assume
properness, and why
Lemma [lemma-extension-separably-closed-ground-field] is stated for
[proper](stacks:01W1) curves.

The Artin–Schreier sequence
$0\to\mathbf F_p\to\mathbf G_a\xrightarrow{\varphi-1}\mathbf G_a\to0$
reduces the cohomology of $\mathbf F_p$ to the coherent cohomology of
$\mathcal O_C$. On the affine line it presents $H^1$ as the cokernel of
$h\mapsto h^p-h$ on $k[t]$, as above. On every curve it gives
$H^q(C,\mathbf F_p)=0$ for $q\geq2$
(Theorem [theorem-cohomology-curves], $(C_3)$).

A general [torsion sheaf](@definition-torsion-sheaves) is reduced to a constant one by two observations.
First, a sheaf supported on finitely many points has no cohomology in
positive degrees. Hence passing to the [normalization](stacks:035N) of a curve, or
extending a sheaf by zero from a dense open subset, changes cohomology
only in degrees zero and one, and only by finite groups
(Lemmas [lemma-normalization-constant-sheaf] and [lemma-removing-finitely-many-points]).
Second, a finite $\mathbf F_\ell$-local system becomes a successive
extension of [constant sheaves](stacks:093Q) on a [finite](stacks:01WH) [étale](stacks:02GI) cover of degree $d$
prime to $\ell$. This cover is given by an $\ell$-Sylow subgroup of the
monodromy. Dividing the trace of the cover by $d$ shows that the local
system is a direct summand of the pushforward of its pullback
(Lemma [lemma-reduction-unipotent-local-system]). We follow the
proof of [Stacks, [03SC](https://stacks.math.columbia.edu/tag/03SC)].

Throughout this appendix, cohomology means cohomology on [$C_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site),
and the sheaves are [classical](@definition-classical-pro-etale-sheaves) in the sense of
Definition [definition-classical-pro-etale-sheaves]: by
Theorem [theorem-classical-sheaves-essential-image] such a sheaf is the inverse image
[$\nu_C^*G$](@proposition-comparison-morphism-inverse-image) of a sheaf $G$ on $C_{\acute{e}t}$ along the [comparison morphism](@proposition-comparison-morphism-inverse-image).
By Theorem [theorem-bounded-below-cohomology-comparison], its cohomology, together with
the restriction and pullback maps, agrees with étale cohomology, so
we carry out all calculations on $C_{\acute{e}t}$ and transport them back by
[$\nu_C^*$](@proposition-comparison-morphism-inverse-image).

Let $p\ge0$ be the characteristic of $k$. In this appendix $\ell$ is
an arbitrary prime, possibly equal to $p$. In characteristic zero the
hypotheses in $(C_4)$ and $(C_6)$ of Theorem [theorem-cohomology-curves] that
$F$ be prime to the characteristic hold automatically. We begin with direct images along [finite](stacks:01WH) morphisms,
which all the reductions below use.
