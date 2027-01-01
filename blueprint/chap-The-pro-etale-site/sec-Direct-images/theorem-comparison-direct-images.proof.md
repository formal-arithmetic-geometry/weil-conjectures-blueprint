+++
kind = "proof"
of = "theorem-comparison-direct-images"
order = 134
uses = ["definition-ind-etale-pro-etale-weakly", "proposition-etale-implications", "lemma-stability", "proposition-pro-etale-affines-form-basis", "theorem-classical-sheaves-essential-image", "lemma-acyclicity-pulled-back-injectives", "lemma-acyclic-resolutions", "lemma-finiteness-small-etale-topoi"]
+++
We work over an [affine](stacks:01HW) open of $Y$ and evaluate on the
covering basis $V=\varprojlim_iV_i$, with $V_i$ [affine](stacks:01HW) and [étale](stacks:02GI)
over $Y$. By (2.6) and
Theorem [theorem-bounded-below-cohomology-comparison], for a sheaf $F$ the map in
degree $q$ is the continuity map

$$
\varinjlim_i H^q_{\acute{e}t}(X\times_YV_i,F)
\longrightarrow
H^q_{\acute{e}t}(X\times_YV,F).
$$

Since $g$ is [quasi-compact](stacks:01K3) and [quasi-separated](stacks:01KK), so are its base
changes, and the map is an isomorphism by continuity of étale
cohomology under affine limits [Stacks, [03Q6](https://stacks.math.columbia.edu/tag/03Q6)]. Using bounded-below
resolutions, or the convergent hypercohomology spectral sequences, we
pass from sheaves to $K$; see [Stacks, [09A6](https://stacks.math.columbia.edu/tag/09A6)].
