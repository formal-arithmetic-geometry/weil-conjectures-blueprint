+++
kind = "proof"
of = "theorem-smooth-base-change-classical-torsion"
order = 691
uses = ["definition-underived-base-change-map", "lemma-identity-pasting", "definition-torsion-sheaves", "lemma-acyclic-resolutions", "lemma-degree-zero-calculation", "lemma-reduction-curve-over-normal-base", "proposition-base-change-larger-algebraically-closed", "lemma-finite-direct-images"]
+++
We argue by induction on $q$. The [degree-zero calculation](@lemma-degree-zero-calculation) starts the
induction. By the reductions above, a hypothetical failure in degree $q$
gives a nonzero sheaf $R^qh_*\underline{\mathbf Z/m}$, and
Proposition [proposition-base-change-larger-algebraically-closed]
says that this sheaf is zero.

A [smooth](stacks:01V5) morphism is [flat](stacks:01U3), [locally of finite presentation](stacks:01TP), and has
geometrically reduced fibres, and so the case of degree zero is
Lemma [lemma-degree-zero-calculation]. Let $q\geq1$ and assume the theorem in
all degrees less than $q$. Fix $n$ invertible on $Y$. Since smoothness is
stable under base change, we may apply the induction hypothesis after
every base change $T\to Y$, which shows that $\mathrm{BC}(g,n,q-1)$ holds. By étale
coordinates and composition of [base change maps](@definition-derived-base-change-map), it suffices to treat the case
where $g$ is [affine](stacks:01S6) and [smooth](stacks:01V5) of [relative dimension](stacks:02NJ) one.

If $\mathrm{BC}(g,n,q)$ failed, Lemma [lemma-reduction-curve-over-normal-base]
would give $S$, $C$, $h$ and $m$ with $R^qh_*\underline{\mathbf Z/m}\neq0$.
These satisfy the hypotheses of
Proposition [proposition-base-change-larger-algebraically-closed]:
by construction $S$ is the spectrum of a normal domain with [algebraically
closed](stacks:09GQ) fraction field, $m$ is invertible on $S$ because it divides $n$, and
$C$ is a [smooth](stacks:01V5) [affine](stacks:01HW) curve over $S$. Therefore the conclusion
$R^qh_*\underline{\mathbf Z/m}=0$ of the proposition is a contradiction.
Hence $\mathrm{BC}(g,n,q)$ holds for [affine](stacks:01S6) $g$ of [relative dimension](stacks:02NJ) one,
and by the reduction above it holds for every [smooth](stacks:01V5) $g$.

Since $f$ and $f'$ are qcqs, both sides commute with the filtered union
$F=\bigcup_nF[n]$, which gives the theorem for $F$ on the [étale sites](stacks:021B).
Finally, Theorem [theorem-comparison-direct-images] transfers the isomorphism and
the [base change map](@definition-derived-base-change-map) from the [étale sites](stacks:021B) to [$Y'_{\mathrm{pro}\acute{e}t}$](@definition-small-pro-etale-site).
