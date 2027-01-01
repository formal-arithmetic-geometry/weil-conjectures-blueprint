+++
kind = "proof"
of = "lemma-stability"
order = 33
+++
Since [weakly étale](@definition-ind-etale-pro-etale-weakly) means that a morphism and its diagonal are [flat](stacks:01U3),
each assertion about [weakly étale](@definition-ind-etale-pro-etale-weakly) morphisms comes down to writing the
relevant diagonal in terms of diagonals and base changes that we already
know to be [flat](stacks:01U3).

Base change preserves flatness of a morphism and its diagonal. For a
composite $V\to U\to X$, the morphism $V\to X$ is [flat](stacks:01U3) as a composite of
[flat](stacks:01U3) morphisms. Its diagonal $\Delta_{V/X}$ is $\Delta_{V/U}$ followed by
$V\times_UV\to V\times_XV$, and the second map is a base change of
$\Delta_{U/X}$. Both maps are [flat](stacks:01U3), and hence so is $\Delta_{V/X}$.

Let $h:U\to V$ be an $X$-morphism between [weakly étale](@definition-ind-etale-pro-etale-weakly) $X$-[schemes](stacks:01IJ). We
factor $h$ as the graph $U\to U\times_XV$ followed by the projection
$U\times_XV\to V$. The graph is a base change of the diagonal of $V/X$,
which is [flat](stacks:01U3), and the projection is a base change of $U\to X$, which is also
[flat](stacks:01U3). Their composite $h$ is therefore [flat](stacks:01U3). Similarly, the diagonal $\Delta_h:U\to
U\times_VU$ is the base change of $\Delta_{U/X}$ along the monomorphism
$U\times_VU\to U\times_XU$, so it is [flat](stacks:01U3) as well. Finally, Zariski locality
follows from the fact that flatness is Zariski local.

On [affine](stacks:01HW) charts, the diagonal of
$\operatorname{Spec}(B)\to\operatorname{Spec}(R)$ is the [closed immersion](stacks:01IO)
$\operatorname{Spec}(B)\to\operatorname{Spec}(B\otimes_RB)$ given by the
multiplication map, so the morphism is [weakly étale](@definition-ind-etale-pro-etale-weakly) exactly when
$R\to B$ and $B\otimes_RB\to B$ are [flat](stacks:00HB). By Zariski locality on source and
target, this describes [weakly étale](@definition-ind-etale-pro-etale-weakly) morphisms on any [affine](stacks:01HW) charts.

For [ind-étale](@definition-ind-etale-pro-etale-weakly) ring maps, base change is clear because tensor products
commute with filtered colimits. For composition, let $R\to B$ and $B\to C$
be [ind-étale](@definition-ind-etale-pro-etale-weakly), with $B=\varinjlim_\alpha B_\alpha$. Each [étale](stacks:02GI)
$B$-algebra $C'$ occurring in a presentation of $C$ is [of finite
presentation](stacks:00F3) over $B$, hence is the base change of an [étale](stacks:02GI) algebra
$C'_\alpha$ over some $B_\alpha$. Since $B_\alpha$ is [étale](stacks:02GI) over $R$,
so is $C'_\alpha$, and $C'$ is the filtered colimit of the [étale](stacks:02GI)
$R$-algebras $C'_\alpha\otimes_{B_\alpha}B_\beta$ for $\beta\geq\alpha$.
Thus $C$ is a filtered colimit of [ind-étale](@definition-ind-etale-pro-etale-weakly) $R$-algebras, and such a
colimit is again [ind-étale](@definition-ind-etale-pro-etale-weakly) [Stacks, [097L](https://stacks.math.columbia.edu/tag/097L)].
