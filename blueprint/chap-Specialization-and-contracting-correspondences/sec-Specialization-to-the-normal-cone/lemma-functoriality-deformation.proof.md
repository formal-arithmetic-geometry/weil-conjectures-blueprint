+++
kind = "proof"
of = "lemma-functoriality-deformation"
order = 1633
+++
All assertions are statements about the algebras
$\mathcal O[I/t]$, and we check them on generators.
The first morphism is defined by $a/t\mapsto f^\#(a)/t$, which makes
sense because $f^\#(a)\in I'$ for $a\in I$.
If $I'=I\mathcal O_{X'}$, the natural map from the base change of the
Rees algebra onto $\mathcal O_{X'\times S}[I'/t]$ is surjective, and it is
injective if $f$ is [flat](stacks:01U3).  On the associated graded algebras, the
generators of $\operatorname{gr}_I$ of positive degree generate the
ideal of elements of positive degree of $\operatorname{gr}_{I'}$.  The
quotient by them is $\mathcal O_{Z'}$, and this proves the assertion
about the zero section.  If $f$ is [proper](stacks:01W1), then $\widetilde f$ is the
[closed immersion](stacks:01IO) followed by the base change of $f$, which is [proper](stacks:01W1).
If $f$ is [smooth](stacks:01V5), it is [flat](stacks:01U3), so $\widetilde f$ is the base change
$X'\times_X\mathcal D_ZX\to\mathcal D_ZX$ of $f$, which is [smooth](stacks:01V5).
