+++
id = "theorem-generic-constructibility-base-change-rj"
kind = "theorem"
title = "Generic constructibility and base change for $Rj_*$"
order = 583
lean = ["AlgebraicGeometry.Etale.exists_hasConstructibleDirectImageBaseChangeOn"]
+++
Let $S$ be [integral](stacks:01OK), and let $j:X\hookrightarrow Y$ be an [open immersion](stacks:01IO) of
$S$-[schemes](stacks:01IJ). For a [constructible](@definition-constructible-sheaves)
$\Fell$-sheaf $F$ on $X_{\acute{e}t}$, there is a nonempty open
$S_0\subset S$ such that

$$
Rj_{S_0,*}(F|_{X_{S_0}})\in\Dbc(Y_{S_0},\Fell),
\tag{6.19}
$$

and such that for every $k$-[scheme](stacks:01IJ) $T\to S_0$ [of finite type](stacks:01T1), with base change
$j_T:X_T\hookrightarrow Y_T$ and projections $g_X:X_T\to X_{S_0}$ and
$g_Y:Y_T\to Y_{S_0}$, the [base change map](@definition-derived-base-change-map)

$$
\beta_T:g_Y^*Rj_{S_0,*}(F|_{X_{S_0}})
\longrightarrow Rj_{T,*}g_X^*(F|_{X_{S_0}})
\tag{6.20}
$$

is an isomorphism.
