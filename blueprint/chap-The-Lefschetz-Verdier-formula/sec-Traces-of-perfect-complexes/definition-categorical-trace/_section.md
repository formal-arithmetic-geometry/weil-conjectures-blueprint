+++
id = "definition-categorical-trace"
kind = "definition"
title = "Categorical trace"
order = 894
lean = ["DerivedCategory.nonempty_exactPairing_Q_obj_rightDual", "CategoryTheory.MonoidalCategory.trace"]
+++
For $P\in\operatorname{Perf}(A)$ put
$P^\vee=R\!\operatorname{Hom}_A(P,A)$. If $v:P\to P$ is a morphism in $D(A)$, its trace is the scalar

$$
\operatorname{tr}_A(v\mid P)=
\left[A\xrightarrow{\operatorname{coev}}P\otimes^{\mathbf L} P^\vee
\xrightarrow{v\otimes^{\mathbf L}1}P\otimes^{\mathbf L} P^\vee
\xrightarrow{\sim}P^\vee\otimes^{\mathbf L} P
\xrightarrow{\operatorname{ev}}A\right]\in A.
$$

Here $\operatorname{coev}$ and $\operatorname{ev}$ are the coevaluation
and evaluation of the dual pair $(P,P^\vee)$ in $D(A)$, and the unlabelled
arrow is the symmetry isomorphism, which includes the Koszul sign.
