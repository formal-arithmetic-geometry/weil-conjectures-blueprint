+++
kind = "proof"
of = "lemma-w-contractible-affines-projective"
order = 70
uses = ["lemma-stability", "proposition-pro-etale-coverings", "proposition-splitting-ind-etale-covers", "theorem-pro-etale-refinements-weakly-etale"]
+++
For the equivalence of the three conditions on an object $W$: by the
Yoneda lemma, $h_W$ is projective exactly when every epimorphism $F\to G$
induces a surjection $F(W)=\Hom(h_W,F)\to\Hom(h_W,G)=G(W)$. If every
epimorphism onto $h_W$ splits, pull an epimorphism $F\to G$ back along a
section $h_W\to G$; the resulting epimorphism onto $h_W$ splits, so the
section lifts to $F$. Conversely, if every epimorphism is surjective on
sections over $W$, then $\mathrm{id}_{h_W}$ lifts along any epimorphism
onto $h_W$.

To see that covers of $U$ split, note that by
Theorem [theorem-pro-etale-refinements-weakly-etale] a
[faithfully flat](stacks:00HB) [weakly étale](@definition-ind-etale-pro-etale-weakly) $D$-algebra can be refined to a [faithfully
flat](stacks:00HB) [ind-étale](@definition-ind-etale-pro-etale-weakly) $D$-algebra. This
refinement splits by Proposition [proposition-splitting-ind-etale-covers], and hence so does the original map. Now, given a cover of the
[affine](stacks:01HW) $U$, we refine it by a finite [affine](stacks:01HW) cover $\{V_j\to U\}$. Its disjoint union
$\coprod_jV_j$ is a single [faithfully flat](stacks:0253) [weakly étale](@definition-ind-etale-pro-etale-weakly) [affine](stacks:01HW) cover,
which therefore has a section $s:U\to\coprod_jV_j$. The sets
$s^{-1}(V_j)$ then form a finite clopen partition of $U$, and on
$s^{-1}(V_j)$ the inclusion into $U$ factors through $V_j$.

If $F\to h_U$ is an epimorphism, then by the definition of an
epimorphism of sheaves $\mathrm{id}_U$ lifts after passing to a covering
of $U$. We refine this covering by the clopen partition just
constructed, so that on each piece $s^{-1}(V_j)$ we have a lift. Since the
pieces are disjoint and cover $U$, the sheaf condition glues these lifts
with no compatibility to check, and the result is a global lift of
$\mathrm{id}_U$, that is, a section. The same argument,
after pulling back an arbitrary epimorphism along a map from $h_U$,
proves projectivity. See [Stacks, [098F](https://stacks.math.columbia.edu/tag/098F), [0990](https://stacks.math.columbia.edu/tag/0990)].
