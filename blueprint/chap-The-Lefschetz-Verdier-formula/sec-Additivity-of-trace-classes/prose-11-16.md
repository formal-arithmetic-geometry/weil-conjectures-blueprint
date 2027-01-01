+++
id = "prose-11-16"
kind = "hidden"
title = "Additivity of trace classes (1)"
order = 930
+++
To compute [local terms](@definition-trace-class-local-terms), we cut $K$ into pieces along a decomposition of
$X$ into an open and a closed part, both invariant under the
[correspondence](@definition-correspondence). For this the [trace class](@definition-trace-class-local-terms) must be additive. For
the trace of an endomorphism of a [perfect complex](stacks:0657), additivity says that
a block triangular matrix has trace equal to the sum of the traces of
its diagonal blocks. By Remark [remark-coherent-additivity] it need not hold for
an arbitrary morphism of [distinguished triangles](stacks:0145): the off-diagonal entry
is not determined by the diagonal ones.

We do not lift the [trace morphism](@definition-trace-morphism) to filtered complexes. Instead we
compare [trace classes](@definition-trace-class-local-terms) directly in the [triangulated category](stacks:0145). By
Definition [definition-trace-class-local-terms], $\operatorname{Tr}_c(u)$ is
obtained by composing the section $\sigma_u:Rc_!A_C\to K\boxtimes\mathbb D_XK$
defined by $u$ with the evaluation kernel $e_K:K\boxtimes\mathbb D_XK\to R\Delta_{X*}\omega_X$
of Definition [definition-trace-morphism]. For a [distinguished triangle](stacks:0145)
$K'\to K\to K''\to K'[1]$, applying $-\boxtimes\mathbb D_XN$ for
$N=K,K',K''$ gives three distinguished rows
$K'\boxtimes\mathbb D_XN\to K\boxtimes\mathbb D_XN\to K''\boxtimes\mathbb D_XN$, which the duals of the
maps of the triangle connect. The evaluation kernels are dinatural and the
sections $\sigma$ are natural along these connecting maps. A diagram chase in the
[triangulated category](stacks:0145) (Proposition [proposition-additivity-trace-classes](1))
then gives $\operatorname{Tr}_c(u)=\operatorname{Tr}_c(u')+\operatorname{Tr}_c(u'')$,
as soon as four groups of morphisms vanish. They play the role of the
off-diagonal entry: for an invariant open–closed decomposition they vanish
for reasons of support.
