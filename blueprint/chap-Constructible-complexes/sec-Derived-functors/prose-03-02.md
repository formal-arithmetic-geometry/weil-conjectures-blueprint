+++
id = "prose-03-02"
kind = "hidden"
title = "Derived functors"
order = 216
+++
Four of the six operations, $f^*$, $Rf_*$, $\otimes^{\mathbf L}$ and
internal Hom, exist for every condensed ring $\Lambda$ on the whole unbounded
[derived categories](stacks:05RU) by the usual resolutions. The remaining two need more work: $Rf_!$ is built
from proper direct image and [extension by zero](stacks:03S3)
(Section [sec-Direct-image-with-compact-support]), and its right adjoint comes from Brown
representability.

Sheaves of $\Lambda_X$-modules can be viewed as module objects over the
ring object $\Lambda_X$ in $\Sh(X_{\mathrm{pro}\acute{e}t},\operatorname{Ab})$, with the tensor product
over $\Lambda_X$ given by the coequalizer of the two actions
$M\otimes\Lambda_X\otimes N\rightrightarrows M\otimes N$. The category of
$\Lambda_X$-modules is Grothendieck abelian. Hence complexes have [K-injective](stacks:070H)
resolutions, which define $Rf_*$ and $\cHom$ [Stacks, [07A5](https://stacks.math.columbia.edu/tag/07A5), [08J7](https://stacks.math.columbia.edu/tag/08J7)]. They also
have [K-flat](stacks:06YN) resolutions, which define $\otimes^{\mathbf L}$, and
$K\otimes^{\mathbf L}-$ is left adjoint to $\cHom(K,-)$ [Stacks, [06YL](https://stacks.math.columbia.edu/tag/06YL)].

The pullback of a $\Lambda_Y$-module $M$ along $f:X\to Y$ is
$f^*M=\Lambda_X\otimes_{f^{-1}\Lambda_Y}f^{-1}M$. Since
$f^{-1}\Lambda_Y\simeq\Lambda_X$ (Lemma [lemma-inverse-image-coefficient-sheaves]), this is just $f^{-1}M$. Therefore $f^*:\operatorname{Mod}(Y_{\mathrm{pro}\acute{e}t},\Lambda)\to
\operatorname{Mod}(X_{\mathrm{pro}\acute{e}t},\Lambda)$ is exact, and on [derived
categories](stacks:05RU) it is left adjoint to $Rf_*:D(X_{\mathrm{pro}\acute{e}t},\Lambda)\to
D(Y_{\mathrm{pro}\acute{e}t},\Lambda)$. For an [open immersion](stacks:01IO) $j:U\to X$, [extension by
zero](stacks:03S3) $j_!:\operatorname{Mod}(U_{\mathrm{pro}\acute{e}t},\Lambda)\to\operatorname{Mod}(X_{\mathrm{pro}\acute{e}t},\Lambda)$ is
exact and left adjoint to $j^*$.

Constructible sheaves will be built from lisse sheaves on the strata of a
[stratification](stacks:09Y1), each extended by zero to all of $X$
(Lemma [lemma-constructible-sheaves] and
Corollary [corollary-coefficient-heart-b]). We fix this [extension by
zero](stacks:03S3) now. Let $a:S\hookrightarrow X$ be a [locally closed immersion](stacks:01IO), for
instance the inclusion of a stratum. Then $S$ is open in its closure, so $a$
factors as $a=i\circ j$, with $j:S\hookrightarrow\overline S$ the [open
immersion](stacks:01IO) into the closure and $i:\overline S\hookrightarrow X$ the [closed
immersion](stacks:01IO). We put

$$
a_!=i_*j_!:\operatorname{Mod}(S_{\mathrm{pro}\acute{e}t},\Lambda)\longrightarrow\operatorname{Mod}(X_{\mathrm{pro}\acute{e}t},\Lambda).
$$

For a $\Lambda_S$-module $L$, the sheaf $a_!L$ restricts to $L$ on $S$,
and its restrictions to $\overline S\setminus S$ and to $X\setminus\overline S$
are zero. Indeed $a^*a_!=j^*i^*i_*j_!=\mathrm{id}$, the sheaf $j_!L$
vanishes on $\overline S\setminus S$, and $i_*$ of a sheaf vanishes on
$X\setminus\overline S$
(Proposition [proposition-extension-zero-restriction-closed-subscheme],
which applies because the [open immersions](stacks:01IO) involved are [quasi-compact](stacks:01K3), $X$
being [Noetherian](stacks:01OV)). The same proposition shows that $j_!$ and $i_*$ are
exact, so $a_!$ is exact. It therefore acts on complexes term by term and defines
$a_!:D(S_{\mathrm{pro}\acute{e}t},\Lambda)\to D(X_{\mathrm{pro}\acute{e}t},\Lambda)$ with no derived functor
needed. Once $Rf_!$ is constructed (Section [sec-Direct-image-with-compact-support]), this
functor is $Ra_!$.
