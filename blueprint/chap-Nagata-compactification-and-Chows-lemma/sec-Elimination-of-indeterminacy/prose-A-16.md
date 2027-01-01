+++
id = "prose-A-16"
kind = "hidden"
title = "Elimination of indeterminacy (8)"
order = 1442
+++
We quote this theorem from [conrad07, Theorem 2.4], with the
auxiliary base equal to $T$, and explain below the structure of its
proof. Note that $Y$ is qcqs, since $p$ is [separated](stacks:01KK) and [of
finite type](stacks:01T1) and $T$ is qcqs. The hypothesis on $f$ says that
$f$ is a [quasi-domination](@definition-quasi-domination) of $V$ over $Y$. We apply the theorem only
when $V=U$, the case of [conrad07, Remark 2.5]. Then the
hypothesis holds automatically, because a section of a [separated](stacks:01KK)
morphism is a [closed immersion](stacks:01IO).

The proof first treats a [quasi-affine](stacks:01SK) $Y\to T$. If $Y\to T$ is
[quasi-affine](stacks:01SK) and $T$ is [affine](stacks:01HW), then $Y$ is a quasi-[affine scheme](stacks:01HW) [of
finite type](stacks:01T1) over $T$, and it embeds in some $\mathbf A^n_T$
[Stacks, [04II](https://stacks.math.columbia.edu/tag/04II)]. The coordinates of $f$ are then finitely many fractions,
and a [blow-up](stacks:01OG) clearing their denominators extends $f$. One first makes
$U$ [schematically dense](stacks:01RB), so that the extended coordinates still satisfy
the equations of $Y$. Using a finite [affine](stacks:01HW) cover of $T$, we then
obtain the [quasi-affine](stacks:01SK) case over a qcqs base. In fact the proof needs this case for opens
$U\subseteq V$ with $U$ not necessarily dense, because the reduction
below applies it to the opens $f^{-1}(Y_i)\subseteq V$, which need not be dense. For
this, a further construction in Conrad's proof keeps the centers outside $V$.

The general case reduces to the [quasi-affine](stacks:01SK) one, and this reduction is
where [Zariski's Main Theorem](@proposition-relative-form-zariski-s-main) enters. The plan is to extend the section
on each [affine](stacks:01HW) open of $Y$ separately. The closure of the section is
then [quasi-finite](stacks:01TD) over the base, hence [quasi-affine](stacks:01SK), and the
[quasi-affine](stacks:01SK) case applies once more.

In detail, choose a finite [affine](stacks:01HW) open cover $Y=\bigcup_iY_i$. Since $T$
is [quasi-separated](stacks:01KK), each $Y_i\to T$ is [quasi-compact](stacks:01K3), and as $Y_i$ is
[affine](stacks:01HW) it is [quasi-affine](stacks:01SK). Hence the [quasi-affine](stacks:01SK) case applies to each
$f|_{f^{-1}(Y_i)}$, and we take a common $V$-[admissible blow-up](@definition-admissible-blow-up)
$T_1\to T$. Let $Z$ be the schematic closure of the image of $f$ in
$Y\times_TT_1$. It meets each $Y_i\times_TT_1$ inside the closed graph
of an extension, which has at most one point over each point of $T_1$.
Since there are finitely many $Y_i$, the fibres of $Z\to T_1$ are
finite. As $Z\to T_1$ is [separated](stacks:01KK) and [of finite type](stacks:01T1), it is
[quasi-finite](stacks:01TD), and it is [quasi-affine](stacks:01SK) by
Proposition [proposition-relative-form-zariski-s-main]. The [quasi-affine](stacks:01SK) case then extends the section into $Z$, and the composite of the two [blow-ups](stacks:01OG) is
$V$-[admissible](@definition-admissible-blow-up) by Lemma [lemma-products-composites-u-admissible-blow].
