+++
id = "lemma-restriction-geometric-generic-fibre"
kind = "lemma"
title = "Restriction to a geometric generic fibre"
order = 839
lean = ["AlgebraicGeometry.Etale.isIso_derivedBaseChangeMap_app_of_isOpenImmersion_of_generic", "AlgebraicGeometry.Etale.isIso_rightDerivedUpperShriekBaseChangeMap_app_of_generic", "AlgebraicGeometry.Etale.isIso_derivedHomUpperStarComparison_of_generic"]
uses = ["definition-constructible-sheaves", "proposition-composition-open-restriction-compactifications-f", "definition-exceptional-base-change-finite", "definition-compactification-refinement"]
+++
In the setting above, let $X$ be a $B$-[scheme](stacks:01IJ) [of finite type](stacks:01T1), let
$h:T\to X$ be a [separated](stacks:01KK) morphism of $B$-[schemes](stacks:01IJ) [of finite type](stacks:01T1), let
$i:Z\to X$ be a [closed immersion](stacks:01IO), and let $L$ on $T$ and $K,M$ on $X$
be bounded [constructible complexes](@definition-constructible-sheaves), with $K\in D^b_{\mathrm{ctf}}(X,A)$. The three maps

$$
\begin{aligned}
g_X^*Rh_*L&\longrightarrow Rh_{\bar\eta,*}g_T^*L,\\
g_Z^*i^!M&\longrightarrow i_{\bar\eta}^!g_X^*M,\\
g_X^*\cHom_X(K,M)&\longrightarrow
\cHom_{X_{\bar\eta}}(g_X^*K,g_X^*M)
\end{aligned}
$$

defined above are isomorphisms.
