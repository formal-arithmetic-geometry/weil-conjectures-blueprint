+++
id = "prose-02-02"
kind = "hidden"
title = "Weakly étale morphisms (1)"
order = 26
+++
The objects we want are inverse limits of [étale](stacks:02GI) $X$-[schemes](stacks:01IJ).
Being such a limit is a condition on a presentation, which is awkward to
work with, so we take as objects the weakly étale $X$-[schemes](stacks:01IJ) of the
following definition. This class is defined by flatness conditions. For this
reason it is stable under base change and composition, and membership in it
is local for the Zariski topology (Lemma [lemma-stability]). We lose
little by the change: after a [faithfully flat](stacks:0253) refinement every weakly
étale [scheme](stacks:01IJ) becomes a limit of [étale](stacks:02GI) [schemes](stacks:01IJ)
(Theorem [theorem-pro-etale-refinements-weakly-etale]).

Typical examples are the [schemes](stacks:01IJ) that the [étale site](stacks:021B) can only reach
through colimits. The [strict henselization](stacks:04GQ)
$\operatorname{Spec}\mathcal O^{\mathrm{sh}}_{X,\bar x}$ is the limit of
the [affine](stacks:01HW) [étale](stacks:02GI) neighbourhoods of $\bar x$, and on $X_{\acute{e}t}$ it
appears only through the stalk at $\bar x$. On $X_{\mathrm{pro}\acute{e}t}$ it is an
object. Similarly
$\operatorname{Spec}\overline{\mathbf F}_q=\varprojlim_m\operatorname{Spec}\mathbf F_{q^m}$
is an object over $\operatorname{Spec}\mathbf F_q$, and for a [profinite
set](stacks:08ZX) $S=\varprojlim S_i$ the [scheme](stacks:01IJ) $X\times S=\varprojlim_i\coprod_{S_i}X$
is an object over $X$. Through the last family the [site](stacks:00VH) sees
[profinite sets](stacks:08ZX), and hence the topology of $\mathbf Z_\ell$.
