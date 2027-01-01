+++
id = "prose-E-10"
kind = "hidden"
title = "Künneth formula for nearby cycles (1)"
order = 1647
+++
To specialize a [trace class](@definition-trace-class-local-terms) we have to specialize the external product
$K\boxtimes \mathbb DK$, so we need the comparison
map from the external product of nearby cycles to the nearby cycles of
the external product to be an isomorphism. We prove this on the classical
[étale site](stacks:021B) by the dimension argument of
[illusie94, Theorem 4.7, pp. 51–53].

In this section and the next three, $S$ is an [excellent](stacks:07QT) [strictly
henselian](stacks:04GF) trait, as announced at the start of this appendix, with separably
closed [residue field](stacks:07BI) $k$, [generic point](stacks:004X) $\eta$, and a chosen geometric
[generic point](stacks:004X) $\bar\eta$.  Let $p$ be the characteristic exponent of
$k$.  The coefficients lie in a finite commutative $\ell$-primary ring
$A$, with $\ell$ invertible on $S$.  On the geometric fibres we use the
ordinary external Künneth formula,
Proposition [proposition-ordinary-external-kunneth]. It applies over the
separably closed field $k$, since passing to an [algebraic closure](stacks:09GS) is a
[purely inseparable](stacks:09HE) extension and does not change the étale [topos](stacks:00XA).

We use two further facts about traits, both from [sga4-5],
*Théorèmes de finitude*, §§3.4 and 3.7.
First, geometric nearby cycles are invariant under extension of
traits, with the corresponding restriction of the inertia action
(loc. cit., 3.7). Second, the calculation in loc. cit., 3.4, describes
them by restriction to the [generic point](stacks:004X) of a coordinate line, as follows.
Let $s'$ be a geometric [generic point](stacks:004X) of the special fibre
$\mathbf A^1_k$ of $\mathbf A^1_S$, and let $S'=(\mathbf A^1_S)_{(s')}$ be
the strict localization of $\mathbf A^1_S$ at $s'$.  This is a
[strictly henselian](stacks:04GF) trait with the same [uniformizer](stacks:09DZ) as $S$.  With
compatible geometric [generic points](stacks:004X), its inertia group fits into an exact sequence

$$
1\longrightarrow P\longrightarrow I'\longrightarrow I
\longrightarrow1,
$$

where $P$ is pro-$p$ (and is trivial when $p=1$).
For $a:W\to\mathbf A^1_S$, put $W'=W\times_{\mathbf A^1_S}S'$, and let $N'$ be the pullback
of $N\in D^b_{\mathrm{ctf}}(W_\eta,A)$.  There is a canonical
identification

$$
(R\Psi_{W/S}N)|_{W_s\times_{\mathbf A^1_k}s'}
\simeq (R\Psi_{W'/S'}N')^P.
\tag{E.2}
$$

Here $(-)^P=R\Gamma(P,-)$ is exact on the discrete
torsion coefficients prime to $p$ under consideration.  The formula comes
from factoring the map from the geometric generic fibre
through the geometric [generic point](stacks:004X) of $S'$, which lies over
$\bar\eta$. The Galois group of the second step is $P$. It is pro-$p$
because the common [uniformizer](stacks:09DZ) identifies the tame inertia quotients.
The formula is compatible with the base change maps for pullback and
with the product maps obtained from $\bar i^*R\bar j_*$. To see this, we
factor the maps of generic fibres in the same way and use that the
adjunctions for direct image are compatible with composition.

The functor of $P$-invariants commutes with tensoring by an object on
which $P$ acts trivially: for a complex $Q$ with
continuous $P$-action and a complex $B$ with trivial $P$-action, the
projection map is an isomorphism

$$
(Q\mathbin{\otimes_A^{\mathbf L}}B)^P
\simeq Q^P\mathbin{\otimes_A^{\mathbf L}}B.
\tag{E.3}
$$

Indeed, $P$-invariants are exact on discrete torsion
$A$-modules.  For a finite quotient $G$ of $P$, the invariants are the
image of the averaging idempotent $|G|^{-1}\sum_{g\in G}g$, since the
$p$-power $|G|$ is invertible in $A$, and this idempotent commutes with
tensoring by $B$.  By continuity we pass from the finite quotients to
$P$, and resolving $B$ by [flat](stacks:00HB) $A$-modules gives the derived identity.

For $X,Y$ [separated](stacks:01KK) [of finite type](stacks:01T1) over $S$, $L$ on $X_\eta$ and $M$
on $Y_\eta$, the comparison map $\Pi_{L,M}$ below is the restriction to
the special fibre of the map

$$
R\bar j_{X*}L_{\bar\eta}\boxtimes
R\bar j_{Y*}M_{\bar\eta}
\longrightarrow
R\bar j_{X\times Y,*}(L_{\bar\eta}\boxtimes M_{\bar\eta})
$$

defined by the base change maps for pullback and the lax monoidal
structure of direct image.
