+++
id = "prose-F-02"
kind = "hidden"
title = "Smoothness and components (1)"
order = 1721
+++
To pass from Lie algebras back to groups we use the following
principle: a closed subgroup of a [connected](stacks:004S) group $G$ with the same Lie
algebra is all of $G$ (Lemma [lemma-connected-components-images-homomorphisms]). For [reduced](stacks:01J0) groups this
is a dimension count: the dimension of a [smooth](stacks:01V5) group equals that
of its tangent space at $1$, and a closed subset of the [irreducible](stacks:004V)
[variety](stacks:020D) $G$ of the same dimension is all of $G$. The difficulty is that
stabilizers and centralizers are defined by equations and need not be
[reduced](stacks:01J0). For example, in characteristic $p$, the subgroup $\mu_p\subset\mathbf G_m$
defined by $x^p=1$ is a single nonreduced point with tangent space
$\operatorname{Lie}(\mathbf G_m)$, and the principle fails. However, Cartier's
theorem (Proposition [proposition-cartier-s-theorem]) shows that this cannot
happen in characteristic zero: every algebraic group is [smooth](stacks:01V5). In the
proof we apply the comultiplication to a nilpotent function at the
identity and divide by an integer, and this division is where we use
characteristic zero. The facts about [connected components](stacks:004S) and images of
homomorphisms in Lemma [lemma-connected-components-images-homomorphisms] are standard
consequences of smoothness and of Chevalley's theorem.
