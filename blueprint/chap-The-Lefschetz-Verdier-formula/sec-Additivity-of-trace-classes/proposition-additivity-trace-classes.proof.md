+++
kind = "proof"
of = "proposition-additivity-trace-classes"
order = 944
uses = ["proposition-etale-implications", "proposition-pro-etale-coverings", "proposition-pro-etale-affines-form-basis", "proposition-construction-independence-rf-shriek", "lemma-external-duality-trace-morphism", "definition-trace-morphism", "lemma-lift-correspondence-invariant-decomposition", "lemma-closed-piece-pushforward", "lemma-kunneth-formula-compact-supports"]
+++
For (1), write $P_{M,N}=M\boxtimes\mathbb D_XN$ on $X\times X$. By
Lemma [lemma-external-duality-trace-morphism] and adjunction, a [cohomological
correspondence](@definition-correspondence) $v$ on $(X,M)$ is a section $\sigma_v:Rc_!A_C\to P_{M,M}$, and by
Definition [definition-trace-class-local-terms] its [trace class](@definition-trace-class-local-terms) is the image of
$e_M\circ\sigma_v:Rc_!A_C\to R\Delta_{X*}\omega_X$, with $e_M$ the evaluation kernel of
Definition [definition-trace-morphism]. Since $-\boxtimes N$ is exact, the triangle
gives three distinguished rows

$$
P_{K',N}\longrightarrow P_{K,N}\longrightarrow P_{K'',N}\longrightarrow P_{K',N}[1],
\qquad N=K,\;K',\;K'',
$$

connected by $\mathrm{id}\boxtimes\mathbb D_X\varepsilon$ from the row of $K$ to that of $K'$,
and by $\mathrm{id}\boxtimes\mathbb D_X\eta$ from the row of $K''$ to that of $K$; their composite vanishes because
$\eta\circ\varepsilon=0$. The evaluation kernels are dinatural,

$$
e_K\circ(\varepsilon\boxtimes\mathrm{id})=e_{K'}\circ(\mathrm{id}\boxtimes\mathbb D_X\varepsilon),
\qquad
e_K\circ(\mathrm{id}\boxtimes\mathbb D_X\eta)=e_{K''}\circ(\eta\boxtimes\mathrm{id}),
$$

and the compatibilities of $u'$ and $u''$ with $u$ give
$(\mathrm{id}\boxtimes\mathbb D_X\varepsilon)\circ\sigma_u=(\varepsilon\boxtimes\mathrm{id})\circ\sigma_{u'}$ and
$(\eta\boxtimes\mathrm{id})\circ\sigma_u=(\mathrm{id}\boxtimes\mathbb D_X\eta)\circ\sigma_{u''}$, by naturality of the
sections in both variables. Now the following holds in any [triangulated category](stacks:0145). Pull back the
row of $K$ along $\mathrm{id}\boxtimes\mathbb D_X\eta:P_{K'',K''}\to P_{K'',K}$ to an object $G$. The
section $\sigma_u$ lifts to $G$, and the defect
$e_K\circ\sigma_u-e_{K'}\circ\sigma_{u'}-e_{K''}\circ\sigma_{u''}$, computed on $G$, vanishes on the
pieces coming from $P_{K',K}$ and from $P_{K,K''}$. The first three vanishing hypotheses make the
lifts used here exist and agree, and the defect then factors through the corner
$P_{K',K''}[1]\to R\Delta_{X*}\omega_X$, which is zero by the fourth. Hence
$e_K\circ\sigma_u=e_{K'}\circ\sigma_{u'}+e_{K''}\circ\sigma_{u''}$, which is (1).

For (2), apply (1) to the [localization triangle](@proposition-extension-zero-restriction-closed-subscheme) $K_U\xrightarrow{\varepsilon}K\xrightarrow{\eta}K_Z\to$ with
$u'=u_U$ and $u''=u_Z$. The two compatibilities are
Lemma [lemma-lift-correspondence-invariant-decomposition](1) and
Lemma [lemma-closed-piece-pushforward]. The four groups vanish for reasons of
support. Since $c_1^{-1}(Z)\subset c_2^{-1}(Z)$, [base change](@proposition-composition-base-change-rf-shriek) gives
$i^*Rc_{1!}c_2^*K_U=0$, and this kills the morphisms from $Rc_!A_C$. The other three groups
involve the corners $K_Z\boxtimes\mathbb D_XK_U$ and $K_U\boxtimes\mathbb D_XK_Z$. These are supported on
$Z\times X$ and $U\times Z$, and are built from $Ri_*$ and $j_!$. Moreover
$K_U\otimes^{\mathbf L}\mathbb D_XK_Z=0$, so the second corner has no morphisms to
$R\Delta_{X*}\omega_X$. The morphisms of degree $-1$ into the first corner are computed
through the [Künneth formula](@lemma-kunneth-formula-compact-supports) and the adjunctions for $i$ and $j$, and they vanish
because $U$ and $Z$ are disjoint.
