+++
id = "lemma-affine-covers-dense-intersection"
kind = "lemma"
title = "Affine covers with dense intersection"
order = 1465
lean = ["AlgebraicGeometry.AffineSpace.projectiveClosure_spec", "AlgebraicGeometry.HasCompactification.of_isQuasiAffine"]
uses = ["definition-compactification-refinement", "lemma-schematic-closure-uniqueness"]
+++
For a [scheme](stacks:01IJ) $X$ [of finite type](stacks:01T1) over a [Noetherian](stacks:01OV) [scheme](stacks:01IJ) $S$, there is
a finite [affine](stacks:01HW) cover $X=\bigcup_{r=1}^m U_r$ whose total
intersection is dense in $X$. If $X\to S$ is [separated](stacks:01KK), then each
$U_r\to S$ has a [projective](stacks:01W8) [compactification](@definition-compactification-refinement).
