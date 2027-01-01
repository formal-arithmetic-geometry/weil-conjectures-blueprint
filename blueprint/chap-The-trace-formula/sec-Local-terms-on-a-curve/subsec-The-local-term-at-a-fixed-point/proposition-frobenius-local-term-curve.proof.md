+++
kind = "proof"
of = "proposition-frobenius-local-term-curve"
order = 995
uses = ["proposition-proper-direct-image-constructible-complexes", "lemma-inverse-image-tensor-product", "proposition-construction-independence-rf-shriek", "proposition-composition-base-change-rf-shriek", "theorem-f-shriek-ell-adic-coefficients", "proposition-sp-unique-adjoint", "lemma-local-terms-point", "definition-pushforward-correspondence", "theorem-proper-pushforward-lefschetz-verdier", "proposition-additivity-trace-classes", "lemma-vanishing-local-term-zero-stalk", "theorem-nagata-s-compactification-theorem", "lemma-schematic-closure-uniqueness", "lemma-passing-schematic-closure", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
Let $i:\{y\}\hookrightarrow X$ and $j:U=X\setminus\{y\}\hookrightarrow X$.
We split $\psi$ along the [localization triangle](@proposition-extension-zero-restriction-closed-subscheme) and compute the two [local
terms](@definition-trace-class-local-terms) separately.

*Splitting $\psi$.* Both pieces are stable under $\Phi_X^m$, and in
fact $((\Phi_X^m)^{-1}\{y\})_{\mathrm{red}}=\{y\}$. Consider the [localization triangle](@proposition-extension-zero-restriction-closed-subscheme)

$$
K_U=j_!j^*K\xrightarrow{\ \varepsilon\ }K\xrightarrow{\ \eta\ }i_*i^*K
\xrightarrow{+1}.
$$

Two base change identities restrict $\psi$ to the pieces. For the open part,
$(\Phi_X^m)^*j_!\simeq j_!(\Phi_X^m|_U)^*$ by base change along inverse
images in the cartesian square. The square for the point, by contrast, is cartesian only after passing to reductions, so there [proper base change](@theorem-proper-base-change-classical-pro) followed by
nilpotent invariance gives $(\Phi_X^m)^*i_*\simeq i_*(\Phi_X^m|_y)^*$. The resulting
correspondences $\psi_U$ on $K_U$ and $i_*\psi_{\bar y}$ on $i_*i^*K$ are the $u_U$ of
Lemma [lemma-lift-correspondence-invariant-decomposition](1) and the $u_Z$ of
Lemma [lemma-closed-piece-pushforward] for the graph $c_m$: they are compatible with $\psi$
along $\varepsilon$ and $\eta$. This compatibility is all that the second half of
Proposition [proposition-additivity-trace-classes] needs.

*Additivity.* The second half of
Proposition [proposition-additivity-trace-classes] applies to the
graph $c_m$, because its hypothesis $\Phi_X^m(\{y\})\subset\{y\}$ holds for
the fixed point $y$. It gives

$$
\operatorname{LT}_y(\psi)
=\operatorname{LT}_y(\psi_U)
+\operatorname{LT}_y(i_*\psi_{\bar y}).
$$

*The two [local terms](@definition-trace-class-local-terms).* The first term is zero by
Lemma [lemma-vanishing-local-term-zero-stalk], since
$(K_U)_{\bar y}=0$. For the second, the description of the closed piece
$u_Z$ in Proposition [proposition-additivity-trace-classes] shows that
$i_*\psi_{\bar y}$ is the [pushforward](@definition-pushforward-correspondence) along $i$ of the [cohomological
correspondence](@definition-correspondence) $\psi_{\bar y}$ on $(y,K_{\bar y})$ for the identity
correspondence of $y$. Its [local term](@definition-trace-class-local-terms) is therefore
[$\operatorname{tr}_A(\psi_{\bar y}\mid K_{\bar y})$](@definition-categorical-trace), the trace on
the [perfect complex](stacks:0657) $K_{\bar y}$, by the compatibility with [proper](stacks:01W1)
pushforward in Theorem [theorem-proper-pushforward-lefschetz-verdier]
and Lemma [lemma-local-terms-point].
