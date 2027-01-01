+++
kind = "proof"
of = "lemma-schematic-closure-uniqueness"
order = 1410
+++
The [scheme-theoretic image](stacks:01R7) is the smallest [closed subscheme](stacks:01IO) through
which $i$ factors. Its ideal is
$\ker(\mathcal O_T\to i_*\mathcal O_U)$, which is [quasi-coherent](stacks:01BE)
because $i$ is [quasi-compact](stacks:01K3) and [quasi-separated](stacks:01KK). Its formation
commutes with flat base change $T'\to T$: pushforward along the
[quasi-compact](stacks:01K3) [quasi-separated](stacks:01KK) $i$ commutes with flat base change, and
pullback along a [flat](stacks:01U3) morphism is exact, so the pullback of the ideal is
the ideal of the base change [Stacks, [081I](https://stacks.math.columbia.edu/tag/081I)]. Restriction to an open of
$T$ is a special case. On an open
where the [immersion](stacks:01IO) is closed the image is therefore $U$ itself, and
this shows that $U$ is open in its image. By construction, a section of
$\mathcal O_{\overline U}$ vanishing on $U$ is zero, which is the
definition of schematic density. For these statements see
[Stacks, [01R8](https://stacks.math.columbia.edu/tag/01R8), [01RG](https://stacks.math.columbia.edu/tag/01RG)].
