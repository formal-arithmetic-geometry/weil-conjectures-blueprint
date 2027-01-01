+++
id = "example-nonzero-rlim-one"
kind = "example"
title = "A nonzero $R^1\\varprojlim$"
order = 93
+++
Without surjective transition maps the [derived limit](stacks:08TC) can be nonzero in
degree one. To see this, work over a [geometric point](stacks:03PO) and evaluate on the final object, which is [weakly
contractible](@definition-weak-contractibility), so that we may compute with abelian groups. Let $M_n=\mathbf Z$
for all $n$, with transition maps multiplication by $\ell$. Then the maps
$M_n\to\mathbf Z$, $m\mapsto\ell^nm$, form a map to the constant tower
$\mathbf Z$ whose cokernel is the tower $(\mathbf Z/\ell^n)$. The constant
tower has limit $\mathbf Z$ and no $R^1\varprojlim$, and $\varprojlim_nM_n=0$,
because an element of $M_0$ in the image of every $M_n$ is divisible by every
power of $\ell$. The long exact sequence of $R\varprojlim$ therefore reads

$$
0\longrightarrow\mathbf Z\longrightarrow\mathbf Z_\ell\longrightarrow R^1\varprojlim_nM_n\longrightarrow0,
$$

so the sections of $R^1\varprojlim_nM_n$ over the point form $\mathbf Z_\ell/\mathbf Z$, an
uncountable group. If the $M_n$
are the groups $H^{q-1}$ of a tower of complexes, this group appears in
$H^q$ of the [derived limit](stacks:08TC) by (2.2).
