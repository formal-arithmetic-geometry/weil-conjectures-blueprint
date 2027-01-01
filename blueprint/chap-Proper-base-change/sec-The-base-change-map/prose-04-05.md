+++
id = "prose-04-05"
kind = "hidden"
title = "The base change map (3)"
order = 316
+++
Equivalently, first apply the unit
$g^*f_*F\to f'_*f'^*g^*f_*F$, and then apply $f'_*$ to
the displayed composite. This construction is natural in $F$, and it applies
equally to sheaves of $\Lambda$-modules.

On sections the map has the following simple description. A section of $g^*f_*F$ over an
[étale](stacks:02GI) $V\to Y'$ is represented by an [étale](stacks:02GI) $W\to Y$, a map $V\to
Y'\times_YW$, and a section over $X\times_YW$. Given such data, the [base change map](@definition-underived-base-change-map) restricts
this section along

$$
X'\times_{Y'}V\longrightarrow X\times_YW,
$$

and it is the sheafification of this map of presheaves.
