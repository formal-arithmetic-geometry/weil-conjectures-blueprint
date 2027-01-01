+++
id = "prose-04-29"
kind = "hidden"
title = "Proper morphisms (1)"
order = 383
+++
[Proper base change](@proposition-proper-base-change-etale-site) for an arbitrary [proper](stacks:01W1) morphism follows from the
case of the projective line
(Proposition [proposition-proper-base-change-projective-line]) by
formal steps. [Finite](stacks:01WH) morphisms satisfy [proper base change](@definition-torsion-pbc-property)
directly, and Lemma [lemma-composition-cancellation] shows that the
property is stable under composition and descends along [proper](stacks:01W1)
surjections. Descent along a [proper](stacks:01W1) surjection $u:X\to Y$ works because
every injective sheaf on $Y$ is a direct summand of $u_*J$ for an
injective sheaf $J$ on $X$, and the hypotheses on $u$ and on the
composite keep $u_*J$ acyclic after base change.

The steps are then as follows. First, composition gives the projection of
$(\mathbf P^1)^n$. Then descent along the [finite](stacks:01WH) surjection
$(\mathbf P^1)^n\to\mathbf P^n$ gives the projection of $\mathbf P^n$,
and with it every [projective](stacks:01W8) morphism. Finally, by [Chow's lemma](@theorem-chow-s-lemma-projective-form) every [proper](stacks:01W1)
morphism is dominated by a [projective](stacks:01W8) one through a [proper](stacks:01W1) surjection,
so a last descent covers all [proper](stacks:01W1) morphisms.
