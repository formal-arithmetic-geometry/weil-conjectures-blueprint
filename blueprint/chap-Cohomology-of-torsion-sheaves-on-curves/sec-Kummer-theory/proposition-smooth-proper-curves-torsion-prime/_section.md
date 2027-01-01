+++
id = "proposition-smooth-proper-curves-torsion-prime"
kind = "proposition"
title = "Smooth proper curves, torsion prime to the characteristic"
order = 1579
lean = ["AlgebraicGeometry.IsConnectedCurve.sheafH_rootsOfUnitySheaf_canonical_of_isProper"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-comparison-morphism-inverse-image", "definition-abelian-variety", "lemma-abelian-variety-commutative", "definition-relative-picard-functor", "theorem-picard-scheme-jacobian-over-separably"]
+++
Let $C$ be [smooth](stacks:01V5), [proper](stacks:01W1) and [connected](stacks:004S) over an [algebraically closed](stacks:09GQ)
field $k$, with [genus](stacks:0BY7) $g$, and let $n\geq1$ be invertible in $k$.
There are canonical identifications

$$
\begin{aligned}
H^0(C,\mu_n)&=\mu_n(k),&
H^1(C,\mu_n)&=J(C)[n](k),\\
H^2(C,\mu_n)&=\mathbf Z/n,&
H^q(C,\mu_n)&=0\quad(q>2).
\end{aligned}
$$

The isomorphism in degree two sends the Kummer boundary of a [line bundle](stacks:01CS)
$L$ to $\deg L\bmod n$.  These identifications commute with extension
of [algebraically closed](stacks:09GQ) fields.
