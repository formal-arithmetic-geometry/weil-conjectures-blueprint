+++
id = "lemma-ext-bound-lattices"
kind = "lemma"
title = "Ext bound for lattices"
order = 444
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.eq_zero_of_cohomologicalDimension_add_two_lt"]
+++
Let $i:Z\hookrightarrow X$ be a [closed immersion](stacks:01IO) with open complement
$j:X\setminus Z\hookrightarrow X$, let $u:S\hookrightarrow Z$ be an [open
immersion](stacks:01IO), put $a=i\circ u$, and let $L_0$ be a [lisse](@definition-lisse-sheaves)
$\mathcal O_{E,S}$-module that is locally free of finite rank. Then for every
[locally closed immersion](stacks:01IO) $b:T\hookrightarrow X$ and every [lisse](@definition-lisse-sheaves)
$\mathcal O_{E,T}$-module $M_0$ that is locally free of finite rank,

$$
\Ext^q_{\mathcal O_E}(a_!L_0,b_!M_0)=0
\quad(q>\operatorname{cd}_\ell(j)+\operatorname{cd}_\ell(S)+2).
\tag{5.1}
$$
