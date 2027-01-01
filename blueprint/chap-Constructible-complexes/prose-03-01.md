+++
id = "prose-03-01"
kind = "hidden"
title = "Constructible complexes"
order = 214
+++
A lisse $E$-sheaf is the analogue of a local system: pro-étale locally it is
isomorphic to $E_X^r$ for some $r$ (Definition [definition-lisse-sheaves] below).
Inside such a sheaf $L$, a lattice is a locally free $\mathcal O_E$-subsheaf
$L_0$ with $L_0[1/\ell]=L$, and the first point of this chapter is that a lattice need
not exist. For an example, glue $0$ and $\infty$ on $\mathbf P^1$ to obtain a nodal curve $X$. Then the infinite
chain $Y$ of projective lines, with $\infty$ on each line glued to $0$ on the next,
maps to $X$ by an [étale](stacks:02GI) covering. Moreover, the group $\mathbf Z$ acts on $Y$ by
translation, simply transitively on the fibres, so $Y\to X$ is an étale
$\mathbf Z$-[torsor](stacks:03AH). Using this [torsor](stacks:03AH) and letting
the generator of $\mathbf Z$ act on $E$ by multiplication by $\ell$, we obtain a
lisse $E$-sheaf of rank one. It has no lattice, because $\ell$ is not a unit of
$\mathcal O_E$, so that multiplication by $\ell$ does not carry any lattice onto
itself. The sheaf comes from the character
$n\mapsto\ell^n$ of $\mathbf Z$, and since this character does not extend continuously to
$\widehat{\mathbf Z}$, the sheaf has no classical counterpart as a system $(F_n)$
(see the discussion before Lemma [lemma-lattices-after-finite-stratification];
the example is in [bhatt-scholze15]).

This matters because every geometric input to the
next chapters ([proper base change](@theorem-proper-base-change-classical-pro), the [cohomology of curves](@theorem-cohomology-curves), [Deligne's generic
base change](@theorem-generic-constructibility-base-change-rj)) is a theorem about torsion sheaves, whereas a rational sheaf has no
reduction modulo $\ell$: since [$E_X$](@lemma-comparison-completed-coefficients) is $\ell$-divisible, we have
$E_X\otimes^{\mathbf L}\mathcal O_E/\pi_E=0$. To use the torsion theory we must
therefore find integral objects inside rational ones, and then pass to their
torsion reductions. The example above shows that this cannot be done globally.

Classically each coefficient ring comes with its own theory:

| coefficients | classical constructible objects |
|---|---|
| finite ring $A$ | constructible étale sheaves of $A$-modules |
| $\mathbf Z_\ell$, $\mathcal O_E$ | systems $(F_n)$ of constructible   $\mathcal O_E/\pi_E^n$-sheaves |
|  | with $F_{n+1}\otimes\mathcal O_E/\pi_E^n\simeq F_n$ |
| $\mathbf Q_\ell$, $E$ | the same systems up to isogeny, that is, with $\ell$ inverted |
| $\overline{\mathbf Q}_\ell$ | a colimit of the categories for all finite $E/\mathbf Q_\ell$ |

On the [pro-étale site](@definition-small-pro-etale-site), by contrast, one local condition covers all of them. Namely, a
$\Lambda_X$-module is constructible if, on the strata of a finite [stratification](stacks:09Y1)
of $X$, it is pro-étale locally of the form $\Lambda_X\otimes_{\Lambda(*)}P$ for
a finitely presented module $P$ over $\Lambda(*)$, the ring of sections over the
point
(Definition [definition-constructible-sheaves]). For finite $A$ these are the
classical constructible sheaves, while for $E$ and $\overline{\mathbf Q}_\ell$ they are lisse on the strata.
For $\mathcal O_E$, on the other hand, the modules $P$ may have torsion, for
example $P=\mathcal O_E/\pi_E$.

The six operations will act on $D^b_{\mathrm{ctf}}(X,\Lambda)$, bounded complexes with
constructible cohomology and finite Tor amplitude. For $\Lambda$ not a finite
ring the Tor condition is automatic, that is, $D^b_{\mathrm{ctf}}(X,\Lambda)=\Dbc(X,\Lambda)$
(Proposition [proposition-ctf-equals-bc]). For a finite ring, however, it
matters: over $\mathbf Z/\ell^2$ the constructible sheaf $\mathbf F_\ell$ has
infinite [Tor dimension](stacks:08FZ) (Section [sec-Constructibility] below).

Over $\mathcal O_E$ the passage to torsion is a criterion: for [Noetherian](stacks:01OV) $X$, a
complex is constructible exactly when it is [derived complete](@definition-derived-adic-completeness) and its reduction
modulo $\pi_E$ is constructible
(Proposition [proposition-integral-constructibility-criterion]). The criterion
is not formal, because the local models of the reductions modulo $\pi_E^n$ must be
made compatible in $n$
(Proposition [proposition-local-structure-integral-constructible-complexes],
Section [sec-Integral-constructible-complexes]). This description is due to Bhatt and
Scholze [bhatt-scholze15].

Over $E$ and $\overline{\mathbf Q}_\ell$, as the nodal curve shows, lattices exist only after
stratifying, and this is enough. After descending from $\overline{\mathbf Q}_\ell$ to a finite
extension $E$ of $\mathbf Q_\ell$ and refining a [stratification](stacks:09Y1), a lisse sheaf has a
lattice on each stratum
(Lemma [lemma-lattices-after-finite-stratification]), and the reductions
of the lattice modulo $\pi_E^n$ are [classical](@definition-classical-pro-etale-sheaves) torsion sheaves
(Lemma [lemma-integral-models]).

On a [connected](stacks:004S) [normal](stacks:033I) [scheme](stacks:01IJ) no [stratification](stacks:09Y1) is needed: there a lattice exists
globally, and lisse $E$-sheaves are continuous representations of
$\pi_1(X,\bar x)$
(Proposition [proposition-lattices-representations-normal-scheme], proved in
Part III).

Dévissage along strata also shows that $\Hom$ out of a constructible
complex commutes with filtered colimits of complexes bounded below
by a common degree
(Lemma [lemma-continuity-ext-out-constructible-complex]); this continuity is
used, together with [descent to a finite $E$](@lemma-descent-finite-coefficient-field), in
Chapter [chap-Construction-of-f].

Throughout this chapter
[schemes](stacks:01IJ) are again [separated](stacks:01KK) and [of finite type](stacks:01T1) over $k$, as in our conventions.
