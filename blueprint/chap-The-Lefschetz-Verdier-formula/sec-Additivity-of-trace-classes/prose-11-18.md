+++
id = "prose-11-18"
kind = "hidden"
title = "Additivity of trace classes (3)"
order = 936
+++
To apply this to an [open subscheme](stacks:01IO) $U$ and its closed
complement $Z$, we need [cohomological correspondences](@definition-correspondence) on the two pieces of the
[localization triangle](@proposition-extension-zero-restriction-closed-subscheme) that are compatible with $u$. For
this the [correspondence](@definition-correspondence) must respect the
decomposition: we need $c_1^{-1}(Z)\subset c_2^{-1}(Z)$.
For the graph of an endomorphism $\varphi$, where
$c_1=\operatorname{id}_X$ and $c_2=\varphi$, this says that
$\varphi(Z)\subset Z$.

It is convenient to work with exceptional
adjoints. Put $\Theta=Rc_{1!}c_2^*:D^b_{\mathrm{ctf}}(X,A)\to D^b_{\mathrm{ctf}}(X,A)$. In these terms a [cohomological correspondence](@definition-correspondence) $u$ on $(X,K)$ is the same as a map
$\widehat u:\Theta K\to K$, its adjoint under $Rc_{1!}\dashv c_1^!$.
Under the invariance condition there are no nonzero maps from
$\Theta K_U$ to $K_Z$, so $u$ restricts to $K_U$ in an essentially unique
way. Let

$$
C_U=c_2^{-1}(U),\qquad C_Z=(c_1^{-1}(Z))_{\mathrm{red}},\qquad
i':C_Z\longrightarrow C,
$$

with $i'$ the [closed immersion](stacks:01IO). By the invariance condition both legs of
$C_U$ land in $U$ and both legs of $C_Z$ land in $Z$; we write
$c_U=(c_{1U},c_{2U}):C_U\to U\times U$ and
$c_Z=(c_{1Z},c_{2Z}):C_Z\to Z\times Z$ for the restricted [correspondences](@definition-correspondence).
