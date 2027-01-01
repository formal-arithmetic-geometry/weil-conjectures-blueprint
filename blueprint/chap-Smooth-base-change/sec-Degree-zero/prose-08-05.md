+++
id = "prose-08-05"
kind = "hidden"
title = "Degree zero"
order = 666
+++
In degree zero the [base change map](@definition-underived-base-change-map) can be computed on sections, even for
sheaves of sets. Sections of $f_*F$ over $V$ are sections of $F$ over
$V\times_YX$, and the question is whether pulling back to a $Y'$-[scheme](stacks:01IJ) $U$
over $V$ creates new sections. It does not when $U\to V$ is [flat](stacks:01U3),
[quasi-compact](stacks:01K3) and [quasi-separated](stacks:01KK) with [geometrically connected](stacks:0362) fibres,
because pullback along such a map does not change sections of the pullback
of an étale sheaf. Moreover, a [flat](stacks:01U3) $g$ [locally of finite presentation](stacks:01TP) with
geometrically reduced fibres factors locally into such a map followed by an
[étale](stacks:02GI) one, and in this way Lemma [lemma-degree-zero-calculation] proves
the isomorphism for every such $g$.
