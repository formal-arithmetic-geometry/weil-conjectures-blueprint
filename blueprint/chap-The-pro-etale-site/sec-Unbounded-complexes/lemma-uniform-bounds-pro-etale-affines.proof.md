+++
kind = "proof"
of = "lemma-uniform-bounds-pro-etale-affines"
order = 163
uses = ["proposition-etale-implications", "lemma-stability", "proposition-pro-etale-affines-form-basis", "definition-classical-pro-etale-sheaves", "theorem-classical-sheaves-essential-image", "lemma-acyclicity-pulled-back-injectives", "definition-underived-base-change-map", "definition-derived-base-change-map", "lemma-identity-pasting", "definition-torsion-sheaves", "lemma-acyclic-resolutions", "theorem-cohomology-curves", "lemma-finiteness-small-etale-topoi", "proposition-proper-base-change-projective-line", "proposition-sp-unique-adjoint", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-finite-direct-images", "lemma-p-torsion-affine-curve-characteristic", "lemma-finite-morphisms-cohomology"]
+++
We write both cohomologies as colimits of étale cohomology of
[schemes](stacks:01IJ) [of finite type](stacks:01T1) over $k$ and bound these uniformly. Write
$U=\varprojlim_iU_i$ and $V=\varprojlim_iV_i$ with $U_i$ [affine](stacks:01HW)
[étale](stacks:02GI) over $X$ and $V_i$ [affine](stacks:01HW) [étale](stacks:02GI) over $Y$, and write
$F=\nu_X^*F_{\acute{e}t}$ (Theorem [theorem-classical-sheaves-essential-image]).
By Theorem [theorem-bounded-below-cohomology-comparison], applied
to the [schemes](stacks:01IJ) $U$ and $X\times_YV$, the cohomology of $F$ on them is the
étale cohomology of $F_{\acute{e}t}$. As $U=\varprojlim_iU_i$ and
$X\times_YV=\varprojlim_iX\times_YV_i$ are limits of qcqs [schemes](stacks:01IJ) with
[affine](stacks:01S6) transition maps, [Stacks, [03Q6](https://stacks.math.columbia.edu/tag/03Q6)] identifies this with the colimit of
the étale cohomology on the $U_i$, respectively on the $X\times_YV_i$.
Each $U_i$ is [affine](stacks:01HW) [of finite
type](stacks:01T1) over $k$ with $\dim(U_i)\leq\dim(X)$, so by [Stacks, [0F0V](https://stacks.math.columbia.edu/tag/0F0V)] we have
$\operatorname{cd}_\ell(U_i)\leq d$ for sheaves of $A$-modules. To bound
cohomology on $X\times_YV_i$ independently of $i$, we choose a finite
[affine](stacks:01HW) open cover of $X$, with $r$ members. Since $X$ and $Y$ are
[separated](stacks:01KK) over $k$, its intersections and their pullbacks to the [affine](stacks:01HW)
$V_i$ are [affine](stacks:01HW); each pullback is [étale](stacks:02GI) over the corresponding
intersection and has dimension at most $\dim(X)$. The alternating
Čech complex has length $r-1$, so the Čech spectral sequence
gives the bound $c=d+r-1$. The last assertion is [Stacks, [0F10](https://stacks.math.columbia.edu/tag/0F10)], which
applies because $g$ is [of finite type](stacks:01T1) over a field with
$\operatorname{cd}_\ell(k)<\infty$
(Lemma [lemma-cohomological-dimension-base-field]).
