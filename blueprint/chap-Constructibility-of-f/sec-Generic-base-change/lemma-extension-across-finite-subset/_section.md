+++
id = "lemma-extension-across-finite-subset"
kind = "lemma"
title = "Extension across a finite subset"
order = 577
lean = ["AlgebraicGeometry.Etale.HasDirectImageBaseChangeOnPlus.of_finite_boundary"]
uses = ["definition-derived-base-change-map"]
+++
Let $S$ be [integral](stacks:01OK) and [affine](stacks:01HW), let $b:Y\to S$ be [projective](stacks:01W8), and let
$j:X\hookrightarrow Y$ be an [open immersion](stacks:01IO) with $X$ [smooth](stacks:01V5) over $S$. Let
$F$ be a [finite locally constant](stacks:093Q) $\Fell$-sheaf on $X_{\acute{e}t}$. Suppose
that there is an open $G\subset Y$ whose [reduced](stacks:01J0) complement
$i:Z\hookrightarrow Y$ is [finite](stacks:01WH) over $S$, such that
$(Rj_*F)|_G\in\Dbc(G,\Fell)$ and such that for every $k$-[scheme](stacks:01IJ) $T\to S$ [of
finite type](stacks:01T1) the [base change map](@definition-derived-base-change-map) $g_Y^*Rj_*F\to Rj_{T,*}g_X^*F$ is an
isomorphism on $G_T$. Then there is a nonempty open $S_0\subset S$ such that
$Rj_{S_0,*}(F|_{X_{S_0}})\in\Dbc(Y_{S_0},\Fell)$ and such that for every
$k$-[scheme](stacks:01IJ) $T\to S_0$ [of finite type](stacks:01T1) the [base change map](@definition-derived-base-change-map)
$g_Y^*Rj_{S_0,*}(F|_{X_{S_0}})\to Rj_{T,*}g_X^*F$ is an isomorphism.
