+++
id = "definition-strict-transform"
kind = "definition"
title = "Strict transform"
order = 1431
lean = ["AlgebraicGeometry.Scheme.IdealSheafData.strictTransform", "AlgebraicGeometry.Scheme.IdealSheafData.strictTransformι", "AlgebraicGeometry.ker_strictTransformι", "AlgebraicGeometry.strictTransform"]
uses = ["lemma-schematic-closure-uniqueness", "definition-admissible-blow-up"]
+++
Let $b:T'\to T$ be the [blow-up](stacks:01OG) of $T$ in a [quasi-coherent](stacks:01BE) ideal of
finite type, with [exceptional divisor](stacks:01OG) $E\subseteq T'$, and let $W\to T$
be a morphism. The *strict transform* of $W$ is the [closed
subscheme](stacks:01IO) of $W\times_TT'$ whose ideal consists of the local sections of
$\mathcal O_{W\times_TT'}$ supported on the inverse image of $E$.
