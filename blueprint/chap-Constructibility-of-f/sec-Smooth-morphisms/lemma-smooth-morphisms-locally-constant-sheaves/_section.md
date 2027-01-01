+++
id = "lemma-smooth-morphisms-locally-constant-sheaves"
kind = "lemma"
title = "Smooth morphisms and locally constant sheaves"
order = 565
lean = ["AlgebraicGeometry.Etale.exists_nonempty_open_smooth_directImage_lisse_baseChange"]
+++
Let $S$ be [integral](stacks:01OK) and let $f:X\to S$ be [separated](stacks:01KK), [smooth](stacks:01V5) and [of finite type](stacks:01T1). For a [finite locally constant](stacks:093Q)
$\Fell$-sheaf $L$ on $X_{\acute{e}t}$, there is a nonempty open
$S_0\subset S$ with the following property. For the restriction
$f_{S_0}:X_{S_0}\to S_0$, the complex $Rf_{S_0,*}L$ is bounded with
[finite locally constant](stacks:093Q) cohomology sheaves, and its formation commutes
with base change. Namely, for every $k$-[scheme](stacks:01IJ) $v:T\to S_0$ [of finite type](stacks:01T1), with
base change $f_T:X_T\to T$ and $v_X:X_T\to X_{S_0}$, the canonical
[base change map](@definition-derived-base-change-map) $v^*Rf_{S_0,*}L\to Rf_{T,*}v_X^*L$ is an isomorphism.
