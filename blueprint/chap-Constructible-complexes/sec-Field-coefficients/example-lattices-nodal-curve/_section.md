+++
id = "example-lattices-nodal-curve"
kind = "example"
title = "The scheme of lattices on the nodal curve"
order = 263
+++
Let $E=\mathbf Q_\ell$ and let $L$ be the sheaf on the nodal curve $X$ from the start of
this chapter, obtained from [$E_Y$](@lemma-comparison-completed-coefficients) on the chain of lines $Y\to X$ by letting
the generator of $\mathbf Z$ act by $\ell$. Over $Y$ the [lattices](@definition-lattice) in
$L|_Y=E_Y$ are the constant [lattices](@definition-lattice) $\ell^m\mathbf Z_\ell$, so over $Y$ the [scheme](stacks:01IJ) of
[lattices](@definition-lattice) is $\coprod_{m\in\mathbf Z}Y$. The generator of $\mathbf Z$ moves the
copy indexed by $m$ to the copy indexed by $m+1$ while translating $Y$. Hence the
[scheme](stacks:01IJ) of [lattices](@definition-lattice) over $X$, which is the quotient by $\mathbf Z$, is a single
copy of $Y$. It is surjective and [étale](stacks:02GI) over $X$, as the lemma says, but it
has no section. Indeed, a section would trivialize the $\mathbf Z$-[torsor](stacks:03AH) $Y\to X$,
whereas $Y$ is [connected](stacks:004S) and $\coprod_{\mathbf Z}X$ is not. This is
the absence of a global [lattice](@definition-lattice) seen geometrically, and the universal
[lattice](@definition-lattice) lives on $Y$, where $L$ becomes constant.
