+++
id = "lemma-schematic-closure-uniqueness"
kind = "lemma"
title = "Schematic closure"
order = 1409
lean = ["AlgebraicGeometry.Scheme.Hom.ker_toImage", "AlgebraicGeometry.Scheme.Hom.image", "AlgebraicGeometry.IsImmersion.instIsOpenImmersionToImageOfQuasiCompact", "AlgebraicGeometry.Scheme.Hom.ker_of_isPullback", "AlgebraicGeometry.Scheme.Hom.ker_pullback_snd", "AlgebraicGeometry.Scheme.Hom.ker_morphismRestrict"]
+++
Let $i:U\to T$ be a [quasi-compact](stacks:01K3) [immersion](stacks:01IO), with $T$ [quasi-separated](stacks:01KK).
Its [scheme-theoretic image](stacks:01R7) $\overline U\subseteq T$ is a [closed
subscheme](stacks:01IO), $U\to\overline U$ is an [open immersion](stacks:01IO), and $U$ is
[scheme-theoretically dense](stacks:01RB) in $\overline U$. The formation of
$\overline U$ commutes with flat base change $T'\to T$, in particular
with restriction to opens of $T$.
