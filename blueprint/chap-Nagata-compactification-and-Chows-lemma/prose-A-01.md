+++
id = "prose-A-01"
kind = "hidden"
title = "Nagata compactification and Chow's lemma"
order = 1402
+++
The main text defines [cohomology with compact support](@proposition-construction-independence-rf-shriek) as in topology:
to push forward along $f:X\to Y$, embed $X$ as an open subset of
something [proper](stacks:01W1) over $Y$, extend by zero and push forward, so that
$Rf_!=Rp_*j_!$ (Proposition [proposition-construction-independence-rf-shriek]).
This definition needs every morphism to have a compactification, and it
needs any two compactifications to be dominated by a third, so that
[proper base change](@theorem-proper-base-change-classical-pro) can show that [$Rf_!$](@proposition-construction-independence-rf-shriek) does not depend on the choice.
The second point is elementary once we use compactifications in which
$X$ is [scheme-theoretically dense](stacks:01RB): the closure of $X$ in the [fibre
product](stacks:01JP) of two of them dominates both
(Proposition [proposition-dense-compactifications-form-cofiltered-category]).
The first point is Nagata's theorem,
Theorem [theorem-nagata-s-compactification-theorem]: every [separated](stacks:01KK)
morphism [of finite type](stacks:01T1) $X\to S$ with $S$ [quasi-compact](stacks:005A) and
[quasi-separated](stacks:01KK) factors as a [quasi-compact](stacks:01K3) [open immersion](stacks:01IO) $X\to\overline
X$ followed by a [proper](stacks:01W1) morphism $\overline X\to S$.

Why is this hard? Locally a compactification is easy to find: if $S$ and
$X$ are [affine](stacks:01HW), we take the closure of $X$ in projective space over $S$.
The difficulty is to glue. For example, cover $X=\mathbf A^1_k$ by
$U_1=\mathbf A^1\setminus\{0\}$ and $U_2=\mathbf A^1\setminus\{1\}$,
compactify each by $\mathbf P^1$, and glue the two copies of $\mathbf
P^1$ along $U_1\cap U_2$. The result is then $\mathbf P^1$ with the three
points $0$, $1$ and $\infty$ doubled, which is not [separated](stacks:01KK). For curves
[blow-ups](stacks:01OG) are not needed, and they would not help either, since [blowing up](stacks:01OG) a
point on a [regular](stacks:02IS) curve does nothing. In dimension at least two, however, the
closures of $U_1\setminus U_2$ and $U_2\setminus U_1$ can meet in the
boundary, and we pull them apart by [blow-ups](stacks:01OG) with centers in the boundary,
which leave $X$ unchanged (Lemma [lemma-separation-closures] and
Proposition [proposition-compactifying-union-two-opens]). Induction
over an [affine](stacks:01HW) cover then gives the theorem over a [Noetherian](stacks:01OV) base
(Section [sec-Proof-of-Nagatas-theorem]), and Noetherian approximation gives the
general case, which we need because [proper base change](@theorem-proper-base-change-classical-pro) is proved over
arbitrary qcqs bases.

[Proper base change](@proposition-proper-base-change-etale-site) itself is computed on projective space, and [Chow's
lemma](@theorem-chow-s-lemma-projective-form) carries it to every [proper](stacks:01W1) morphism
(Section [sec-Proper-morphisms]). We use it in the form of
Theorem [theorem-chow-s-lemma-projective-form]: for a [proper](stacks:01W1)
morphism $X\to S$ there is a [proper](stacks:01W1) surjection $\widetilde X\to X$ with
$\widetilde X$ [projective](stacks:01W8) over $S$.
