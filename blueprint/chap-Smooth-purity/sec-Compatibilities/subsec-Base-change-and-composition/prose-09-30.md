+++
id = "prose-09-30"
kind = "hidden"
title = "Base change and composition (1)"
order = 797
+++
Fix a cartesian square

$$
\begin{CD}
X' @>{g'}>> X\\
@V{f'}VV @VV{f}V\\
Y' @>{g}>> Y,
\end{CD}
$$

with $f$ [smooth](stacks:01V5) of pure [relative dimension](stacks:02NJ) $d$, and a map $A\to B$ of
finite commutative rings killed by a power of $\ell$. A subscript $B$
denotes extension of scalars, as in
Definition [definition-sp-scalar-extension].

**Base change.** The statement of
Proposition [proposition-compatibility-purity-base-change] needs an
[exceptional base change isomorphism](@definition-exceptional-base-change-map) for $\mathbf Z_\ell$. It is obtained as a limit of
the finite ones, and the limit exists once the finite isomorphisms commute
with the reduction maps, that is, once base change commutes with change of
coefficients. To state this we name the four comparison maps
involved. For $M\in D^b_{\mathrm{ctf}}(X_{\mathrm{pro}\acute{e}t},A)$ and $K\in D^b_{\mathrm{ctf}}(Y_{\mathrm{pro}\acute{e}t},A)$, let
$b^f(M):(Rf_{!,A}M)_B\xrightarrow{\sim}Rf_{!,B}M_B$ and
$c^f(K):(f_A^!K)_B\xrightarrow{\sim}f_B^!K_B$ be the change-of-coefficients
maps of Lemma [lemma-sp-reduction]. With
$g'^*:D^b_{\mathrm{ctf}}(X_{\mathrm{pro}\acute{e}t},A)\to D^b_{\mathrm{ctf}}(X'_{\mathrm{pro}\acute{e}t},A)$ and
$g^*:D^b_{\mathrm{ctf}}(Y_{\mathrm{pro}\acute{e}t},A)\to D^b_{\mathrm{ctf}}(Y'_{\mathrm{pro}\acute{e}t},A)$, let
$\beta_{f,A}(M):g^*Rf_{!,A}M\xrightarrow{\sim}Rf'_{!,A}g'^*M$ be
the base change map for compact support, and let
$e_{f,A}(K):g'^*f_A^!K\xrightarrow{\sim}f'^!_Ag^*K$ be the
[exceptional base change isomorphism](@definition-exceptional-base-change-map) of
Proposition [proposition-exceptional-inverse-image-smooth-morphism](3). The claim is

$$
\beta_{f,B}(M_B)\circ g^*(b^f(M))
=b^{f'}(g'^*M)\circ\bigl(\beta_{f,A}(M)\bigr)_B,
\tag{9.22}
$$

$$
c^{f'}(g^*K)\circ(e_{f,A}(K))_B
=e_{f,B}(K_B)\circ g'^*c^f(K).
\tag{9.23}
$$

Both identities say that two ways of passing from $(A,Y)$ to $(B,Y')$
give the same map: changing coefficients first and then base, or the other
way round. We prove the first by splitting [$Rf_!$](@proposition-construction-independence-rf-shriek) into an open and a [proper](stacks:01W1)
part, and deduce the second from the first by transposition.

To prove (9.22), choose a compactification
$f=\bar f\circ j$ and pull it back to $Y'$. Since $b$ and $\beta$ for $f$
are the composites of those for $j$ and for $\bar f$, it suffices to treat
these two cases. For the [open immersion](stacks:01IO) $j$, [extension by zero](stacks:03S3) commutes
with pullback and with [extension of scalars](@definition-sp-scalar-extension), and both sides of
(9.22) are this identification. For the [proper](stacks:01W1) map $\bar f$, both $b^{\bar f}$ and [proper base change](@theorem-proper-base-change-classical-pro) are
transposes of the counit of $L\bar f^*\dashv R\bar f_*$, the first after
[extension of scalars](@definition-sp-scalar-extension) and the second after pullback; here we work on the [derived
categories](stacks:05RU) of sheaves of $A$-modules on the [pro-étale sites](@definition-small-pro-etale-site). Therefore
both sides of (9.22) transpose to the
pulled-back counit with scalars extended.

For the second identity, recall that $c^f$ and $e_{f,A}$ are defined by
transposing the counit composed with $(b^f)^{-1}$, respectively with
$\beta_{f,A}^{-1}$ (see (9.16)). Transposing both
sides of (9.23) under
$Rf'_{!,B}\dashv f'^!_B$ thus gives two maps
$Rf'_{!,B}\bigl(g'^*((f_A^!K)_B)\bigr)\to g^*K_B$. Each is built from the
counit $\varepsilon_{f,A}(K)$, the comparisons $b$ and the base change
maps $\beta$, and the counit commutes with [extension of scalars](@definition-sp-scalar-extension) and with
pullback. By naturality of $b$ and $\beta$, the two maps therefore agree
once (9.22) holds.

These two identities let us assemble the finite base change maps into a
single map of towers. Its levels are linked by the change-of-coefficients
maps along $\mathcal O_E/\ell^{n+1}\to\mathcal O_E/\ell^n$.

Let $E/\mathbf Q_\ell$ be a finite extension and work in the category of
towers of (9.18). [Extension by zero](stacks:03S3) and proper
base change define $\beta_{f,\bullet}:g^*Rf_{!,\bullet}\to Rf'_{!,\bullet}g'^*$,
and transposing $g^*(\varepsilon_{f,\bullet})\circ\beta_{f,\bullet}^{-1}$
under the adjunction on towers for $f'$ defines
$e_{f,\bullet}:g'^*f_\bullet^!\to f'^!_\bullet g^*$. At
level $n$ these are $\beta_{f,\mathcal O_E/\ell^n}$ and the [exceptional
base change map](@definition-exceptional-base-change-map) with coefficients $\mathcal O_E/\ell^n$, so they are
isomorphisms; for the second, this is
Proposition [proposition-exceptional-inverse-image-smooth-morphism](3) with
$\Lambda=\mathcal O_E/\ell^n$. Moreover, the transition maps of [$f_\bullet^!$](@proposition-sp-tower-geometric) are
induced by the change-of-coefficients maps $c$
(Proposition [proposition-sp-tower-geometric]), and by
(9.23) the levels of $e_{f,\bullet}$
commute with them. So $e_{f,\bullet}$ is an isomorphism of functors on
towers. In particular, for a normalized tower $K_\bullet$ both
$g'^*f_\bullet^!K_\bullet$ and $f'^!_\bullet g^*K_\bullet$
are normalized.

The functors $\operatorname{red}$ of Lemma [lemma-sp-tower-adjunction-foundation]
carry the maps over $\mathcal O_E$ (base change, composition, counits and
transposes) to the maps on towers. We check this in steps. First, the functor
[$\operatorname{red}$](@lemma-sp-tower-adjunction-foundation) is a derived pullback of [ringed topoi](stacks:01D3), so it
commutes with $g^*$ by associativity of derived pullbacks, and it commutes
with [extension by zero](stacks:03S3) because the right adjoints commute. Next, for [proper](stacks:01W1)
$\bar f$, the comparison
$\operatorname{red}_YR\bar f_*M\to R\bar f_{*,\bullet}\operatorname{red}_XM$ is the
transpose of [$\operatorname{red}_X$](@lemma-sp-tower-adjunction-foundation) of the counit of $\bar f^*\dashv R\bar f_*$,
and its level $n$ is the change-of-coefficients map of
Lemma [lemma-change-coefficients-direct-image] for
$\mathcal O_E\to\mathcal O_E/\ell^n$. As evaluations detect isomorphisms,
the comparison is an isomorphism for $M\in\Dbc(X,\mathcal O_E)$. Composing
with the compatibility with $j_!$ we obtain the comparison
$\operatorname{red}_YRf_{!,\mathcal O_E}M\simeq Rf_{!,\bullet}\operatorname{red}_XM$
for a compactification $f=\bar f\circ j$. The formal argument in the proof of
Proposition [proposition-six-operations-change-coefficients] shows that,
under these comparisons, [$\operatorname{red}$](@lemma-sp-tower-adjunction-foundation) carries the unit and counit of
$\bar f^*\dashv R\bar f_*$ over $\mathcal O_E$ to the unit and counit on towers.
Since the base change and composition isomorphisms of
Proposition [proposition-composition-base-change-rf-shriek] are composites
of such units and counits and of the identifications of pullbacks and of
[extensions by zero](stacks:03S3), [$\operatorname{red}$](@lemma-sp-tower-adjunction-foundation) carries them, with coefficients
$\mathcal O_E$, to $\beta_{f,\bullet}$ and to the corresponding composition
isomorphisms on towers. For the counit, the adjunction of
Proposition [proposition-sp-integral-adjunction] is transported from the
adjunction on towers, so [$\operatorname{red}_Y$](@lemma-sp-tower-adjunction-foundation) carries
$\varepsilon_f(K)$ to $\varepsilon_{f,\bullet}(\operatorname{red}_YK)$, once the
sources are identified by this comparison and by the isomorphism
$\operatorname{red}_Xf^!_{\mathcal O_E}K\simeq f^!_\bullet\operatorname{red}_YK$
of its proof. Since a transpose is determined by the counit, [$\operatorname{red}$](@lemma-sp-tower-adjunction-foundation)
also carries transposes under $Rf_{!,\mathcal O_E}\dashv f^!_{\mathcal O_E}$ to
transposes on towers. Finally, by
Lemma [lemma-sp-tower-adjunction-foundation], $\operatorname{red}$ is an
equivalence on [$\Dbc(-,\mathcal O_E)$](@definition-constructible-sheaves) whose inverse is $R\varprojlim$. A
morphism of [$\Dbc(-,\mathcal O_E)$](@definition-constructible-sheaves) is therefore $R\varprojlim$ of its image under
[$\operatorname{red}$](@lemma-sp-tower-adjunction-foundation), up to the unit isomorphisms
$M\simeq R\varprojlim\operatorname{red}M$.

Let $K\in\Dbc(Y,\mathcal O_E)$, and let
$\operatorname{red}_YK=(K/\ell^n)_n$ be its tower of reductions
(Lemma [lemma-sp-tower-adjunction-foundation]). Since inverse image commutes
with reduction modulo $\ell^n$, and
$f_{\mathcal O_E}^!K\simeq R\varprojlim_nf_{\mathcal O_E/\ell^n}^!(K/\ell^n)$
by Proposition [proposition-sp-integral-adjunction] and
(9.20), both sides below are $R\varprojlim_n$
of the corresponding terms at level $n$ for $K/\ell^n$. Applying
$R\varprojlim$ to $e_{f,\bullet}$ at [$\operatorname{red}_YK$](@lemma-sp-tower-adjunction-foundation) we obtain the
integral [exceptional base change isomorphism](@definition-exceptional-base-change-map)

$$
g'^{*}f_{\mathcal O_E}^{!}K
\xrightarrow{\sim}f'^{!}_{\mathcal O_E}g^{*}K;
\tag{9.24}
$$

for $E=\mathbf Q_\ell$ the coefficients are $\mathbf Z_\ell$. With coefficients $E$
we define exceptional base change by inverting $\ell$ in
(9.24) on integral models. This is possible because $f^*$,
[$f^!$](@theorem-existence-exceptional-inverse-image) and [$Rf_!$](@proposition-construction-independence-rf-shriek) with coefficients $E$ are the integral functors with $\ell$
inverted (Proposition [proposition-sp-rational]). With coefficients $\overline{\mathbf Q}_\ell$ nothing
has to be assembled: [$\Dbc(X,\overline{\mathbf Q}_\ell)$](@definition-constructible-sheaves) consists of modules over the condensed ring
$\overline{\mathbf Q}_\ell$ itself, on which $f^*$, [$Rf_!$](@proposition-construction-independence-rf-shriek) and [$f^!$](@theorem-existence-exceptional-inverse-image) are defined directly, and
the exceptional base change map is the one of
Definition [definition-exceptional-base-change-map] for these functors. No colimit over finite
extensions of $\mathbf Q_\ell$ and no compatibility between them is needed. That it
is an isomorphism for [smooth](stacks:01V5) $f$ follows from
Proposition [proposition-compatibility-purity-base-change] below, whose proof over $\overline{\mathbf Q}_\ell$ does not
use it: with the sources identified, the map is $\gamma_{f'}(g^*K)\circ\bigl(g'^*\gamma_f(K)\bigr)^{-1}$, a composite of isomorphisms.

In each case the map obtained is the exceptional base change map of
Definition [definition-exceptional-base-change-map]. For $\mathcal O_E$,
the map of the definition is the transpose under
$Rf'_{!,\mathcal O_E}\dashv f'^!_{\mathcal O_E}$ of
$g^*(\varepsilon_f(K))\circ\beta^{-1}$. By the preceding paragraph,
[$\operatorname{red}$](@lemma-sp-tower-adjunction-foundation) carries this composite to
$g^*(\varepsilon_{f,\bullet})\circ\beta_{f,\bullet}^{-1}$ at
[$\operatorname{red}_YK$](@lemma-sp-tower-adjunction-foundation), and it carries the transpose to the transpose on
towers, which is $e_{f,\bullet}(\operatorname{red}_YK)$. Hence the map of
the definition is $R\varprojlim$ of $e_{f,\bullet}(\operatorname{red}_YK)$,
that is, (9.24). For $E$ we argue in
the same way, with extension of scalars along $\mathcal O_E\to E$ in place of [$\operatorname{red}$](@lemma-sp-tower-adjunction-foundation). Indeed, extension of scalars commutes
with $g^*$, [extension by zero](stacks:03S3) and $R\bar f_*$ through the
change-of-coefficients maps of
Definition [definition-change-of-coefficients-maps], and by
Proposition [proposition-six-operations-change-coefficients] it carries the
units and counits of $\bar f^*\dashv R\bar f_*$ and of $Rf_!\dashv f^!$ to
the corresponding units and counits. So it carries the base change maps for
[$Rf_!$](@proposition-construction-independence-rf-shriek), the counits, and therefore the [exceptional base change maps](@definition-exceptional-base-change-map) over
$\mathcal O_E$ to those over $E$. In the same way extension of scalars along
$\mathbf Z_\ell\to\overline{\mathbf Q}_\ell$ carries those over $\mathbf Z_\ell$ to those over $\overline{\mathbf Q}_\ell$, which
are defined directly with the functors over $\overline{\mathbf Q}_\ell$.

With the [exceptional base change map](@definition-exceptional-base-change-map) in place for every
admissible coefficient ring, we can state that [$\gamma_f$](@theorem-smooth-purity-all-admissible-coefficients) commutes with it.
For $g$ the inclusion of a closed point $y$ of $Y$, this says that
[$\gamma_f$](@theorem-smooth-purity-all-admissible-coefficients) restricts on the fibre $X_y$ to the isomorphism [$\gamma$](@theorem-smooth-purity-all-admissible-coefficients) of the
[smooth](stacks:01V5) $\kappa(y)$-[scheme](stacks:01IJ) $X_y$.
