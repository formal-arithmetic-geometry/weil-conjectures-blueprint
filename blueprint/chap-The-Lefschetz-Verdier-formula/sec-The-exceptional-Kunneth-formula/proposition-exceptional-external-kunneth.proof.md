+++
kind = "proof"
of = "proposition-exceptional-external-kunneth"
order = 909
uses = ["definition-underived-base-change-map", "definition-derived-base-change-map", "lemma-naturality-pasting-comparison", "theorem-comparison-over-henselian-pair-degree", "definition-torsion-sheaves", "lemma-acyclic-resolutions", "theorem-cohomology-curves", "lemma-finiteness-small-etale-topoi", "proposition-proper-base-change-projective-line", "theorem-proper-base-change-classical-pro", "proposition-construction-independence-rf-shriek", "proposition-forgetting-supports-composition", "definition-exceptional-base-change-finite", "proposition-exceptional-inverse-image-smooth-morphism", "lemma-kunneth-field-coefficients", "definition-verdier-dual-evaluation", "lemma-external-duality-trace-morphism", "definition-relative-picard-functor", "lemma-finite-direct-images", "lemma-finite-morphisms-cohomology"]
+++
Both sides of $\alpha$ are exact in each variable, so by dévissage it is
enough to check $\alpha$ on generators.
First, for constant coefficients we compute [$f_i^!$](@theorem-existence-exceptional-inverse-image) by
Theorem [theorem-smooth-purity-all-admissible-coefficients] for [smooth](stacks:01V5) maps and by localization, and check $\alpha$ directly. Next, general coefficients are built from [extensions by zero](stacks:03S3) $j_!F$ of [lisse sheaves](@definition-lisse-sheaves).
Since [$f^!$](@theorem-existence-exceptional-inverse-image) does not commute with $j_!$, we replace $j_!$ by
$Rj_*$, which does. The difference has smaller support, and we treat it
by induction. For the classical statements we refer to
[sga5, III, (1.6.4), (1.7.3), Proposition 1.7.4 and (3.1.1)].

*Constant and [lisse](@definition-lisse-sheaves) coefficients.*
First let the coefficients be constant. For [smooth](stacks:01V5) $f_i$ of relative
dimensions $d_i$, Theorem [theorem-smooth-purity-all-admissible-coefficients] identifies [$f_i^!L_i$](@theorem-existence-exceptional-inverse-image)
with $f_i^*L_i(d_i)[2d_i]$, and [$(f_1\times f_2)^!$](@theorem-existence-exceptional-inverse-image) with
$(f_1\times f_2)^*(d_1+d_2)[2d_1+2d_2]$, so both sides of $\alpha$ become
the same twisted pullback. That $\alpha$ is this identification follows from
the compatibility of the trace map (Definition [definition-trace-map])
with products. Indeed, $\alpha$ is defined through the counits, and for
a [smooth](stacks:01V5) map the [trace map](@definition-trace-map) is the counit composed with [$\gamma_f$](@theorem-smooth-purity-all-admissible-coefficients).

For [closed immersions](stacks:01IO) we use the [localization triangle](@proposition-extension-zero-restriction-closed-subscheme) and the case of
[ordinary external Künneth where one factor is the identity](@lemma-kunneth-one-identity-factor), applied
to the complementary [open immersions](stacks:01IO). In general, every map factors locally as a
[closed immersion](stacks:01IO) followed by a [smooth](stacks:01V5) projection of affine spaces. Since
$\alpha$ is compatible with composition of morphisms and with
restriction to [open subschemes](stacks:01IO), Zariski localization gives the constant case for general
maps. Next, [lisse](@definition-lisse-sheaves) finite flat coefficients become constant with finite projective values on an [étale](stacks:02GI) cover, so descent gives the [lisse](@definition-lisse-sheaves) case, and then the case of bounded perfect [lisse](@definition-lisse-sheaves) models. In each of these steps the isomorphism we obtain is $\alpha$ itself:
for [smooth](stacks:01V5) maps because [$\gamma_f$](@theorem-smooth-purity-all-admissible-coefficients) identifies the counit with the [trace map](@definition-trace-map), and for localization and descent because $\alpha$ is natural
and compatible with restriction.

*General coefficients.*
A [constructible complex](@definition-constructible-sheaves) is [lisse](@definition-lisse-sheaves) on a dense open, and the rest has
smaller support. We therefore argue by induction on the sum of the dimensions of the supports
of $L_1,L_2$. Pushforward along [closed immersions](stacks:01IO) is compatible with
$\alpha$ by [proper base change](@theorem-proper-base-change-classical-pro) and the exceptional exchange of
Corollary [corollary-verdier-exchange-formulas]. Hence we may first assume that the
support is the entire base. As both sides of $\alpha$ are exact in each
variable, a finite constructible [stratification](stacks:09Y1),
bounded flat models and two-out-of-three reduce us to generators
$j_{i!}F_i$ for dense open $j_i:U_i\hookrightarrow Y_i$, with $F_i$
a [lisse sheaf](@definition-lisse-sheaves) with finite projective stalks
(Lemma [lemma-flat-models-generators]).

Since [$f_i^!$](@theorem-existence-exceptional-inverse-image) does not commute with $j_{i!}$ in
general, we pass through $Rj_{i*}$. Let $j'_i$ and $f_{i,U}$ be
the base changes of $j_i$ and $f_i$. The exceptional exchange
$f_i^!Rj_{i*}\simeq Rj'_{i*}f_{i,U}^!$ is the mate, under the right
adjoints, of [base change](@proposition-composition-base-change-rf-shriek) for [$Rf_{i!}$](@proposition-construction-independence-rf-shriek) along the [open immersion](stacks:01IO). Hence
it is compatible with the counits used to define $\alpha$. By this
exchange and the [ordinary external Künneth formula](@proposition-ordinary-external-kunneth), the comparison on
$(Rj_{1*}F_1,Rj_{2*}F_2)$ is the pushforward of the [lisse](@definition-lisse-sheaves) comparison.
Let $z_i:Z_i\hookrightarrow Y_i$ be the closed complement of $U_i$. In
the triangles

$$
j_{i!}F_i\longrightarrow Rj_{i*}F_i\longrightarrow
z_{i*}z_i^*Rj_{i*}F_i\xrightarrow{+1},
$$

the third term is still [constructible](@definition-constructible-sheaves) of [finite Tor amplitude](@definition-constructible-sheaves) by
Proposition [proposition-six-operations-dctf], and its support has smaller dimension.
Since $\alpha$ is natural, it maps the corresponding
triangles to each other in each variable. By induction and two-out-of-three, first
in one variable and then in the other, we obtain $\alpha$ for
$(j_{1!}F_1,j_{2!}F_2)$.
