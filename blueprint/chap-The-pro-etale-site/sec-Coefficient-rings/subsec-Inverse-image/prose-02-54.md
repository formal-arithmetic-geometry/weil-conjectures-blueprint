+++
id = "prose-02-54"
kind = "hidden"
title = "Inverse image (1)"
order = 186
+++
Every base change argument below compares a module over $\Lambda_Y$ with
its pullback to $X$, and for this we want the pullback of a
$\Lambda_Y$-module to be its inverse image as a sheaf, with no tensor
product. For [coherent sheaves](stacks:01BV) this fails, since
$f^*M=\mathcal O_X\otimes_{f^{-1}\mathcal O_Y}f^{-1}M$ and
$f^{-1}\mathcal O_Y\ne\mathcal O_X$ in general. For our coefficient sheaves
the two notions agree, because all coefficient sheaves are pulled back
from the point. The same holds for their [Tate twists](@definition-tate-twists), where $\ell$
is invertible.

The second part of the next lemma says that extension of scalars to a
finite extension $E'/E$ is a finite direct sum. We use this, for instance,
in the proof of
Proposition [proposition-proper-direct-image-constructible-complexes].
