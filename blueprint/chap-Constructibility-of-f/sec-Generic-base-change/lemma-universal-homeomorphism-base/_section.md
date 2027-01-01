+++
id = "lemma-universal-homeomorphism-base"
kind = "lemma"
title = "Universal homeomorphisms of the base"
order = 579
lean = ["AlgebraicGeometry.Etale.HasConstructibleDirectImageBaseChangeOn.of_isFinite_of_surjective"]
+++
Let $S$ be [integral](stacks:01OK), let $j:X\hookrightarrow Y$ be an [open immersion](stacks:01IO) of
$S$-[schemes](stacks:01IJ), and let $F$ be a [constructible](@definition-constructible-sheaves) $\Fell$-sheaf on $X_{\acute{e}t}$.
Let $S'\to S$ be a [finite](stacks:01WH) [universal homeomorphism](stacks:04DD) with $S'$ [integral](stacks:01OK), let
$X'=(X_{S'})_{\mathrm{red}}$ and $Y'=(Y_{S'})_{\mathrm{red}}$, let
$j':X'\hookrightarrow Y'$ be the [open immersion](stacks:01IO), and let $F'$ be the
pullback of $F$ to $X'$. Suppose that there is a nonempty open
$U'\subset S'$ such that $Rj'_{U',*}(F'|_{X'_{U'}})\in\Dbc(Y'_{U'},\Fell)$
and such that for every $k$-[scheme](stacks:01IJ) $T'\to U'$ [of finite type](stacks:01T1) the [base
change map](@definition-derived-base-change-map) for $j'$ along $T'$ is an isomorphism. Then there is a nonempty
open $U\subset S$ with the same two properties for $j$ and $F$.
