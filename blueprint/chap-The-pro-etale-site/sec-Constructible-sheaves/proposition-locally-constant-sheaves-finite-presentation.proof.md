+++
kind = "proof"
of = "proposition-locally-constant-sheaves-finite-presentation"
order = 147
uses = ["lemma-stability", "proposition-pro-etale-coverings", "theorem-classical-sheaves-essential-image", "lemma-torsors-under-classical-groups"]
+++
A [locally constant](stacks:093Q) sheaf with model $M$ is the same as a [torsor](stacks:03AH) under the
automorphism sheaf of the [constant sheaf](stacks:093Q) $\underline M$, so the
proposition follows from the lemma once we know that this automorphism
sheaf is [classical](@definition-classical-pro-etale-sheaves).

Decompose $X$ into the open pieces on which the constant model has a
fixed isomorphism type, and fix a finitely presented module $M$. A
presentation $\Lambda^m\to\Lambda^n\to M\to0$ identifies the internal
endomorphism sheaf of $\underline M$ with the kernel of
$\underline M^{\,n}\to\underline M^{\,m}$. Since the [constant sheaf](stacks:093Q)
functor is exact, this kernel is the [constant sheaf](stacks:093Q) on
$\operatorname{End}_\Lambda(M)$, and so the automorphism sheaf of
$\underline M$ is the constant discrete group
$\operatorname{Aut}_\Lambda(M)$. Hence
$\mathit{Isom}(\underline M,F)$ is a [torsor](stacks:03AH) under this [classical](@definition-classical-pro-etale-sheaves) group,
and by Lemma [lemma-torsors-under-classical-groups] it has sections étale locally.
Since $F$ is obtained from this [torsor](stacks:03AH) by twisting $\underline M$, it is
the pullback of the corresponding twist of the constant étale sheaf,
and so it is [classical](@definition-classical-pro-etale-sheaves). This is the descent argument of [Stacks, [099Y](https://stacks.math.columbia.edu/tag/099Y)].
