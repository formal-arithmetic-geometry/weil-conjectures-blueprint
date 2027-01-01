+++
id = "definition-relative-picard-functor"
kind = "definition"
title = "Relative Picard functor"
order = 1521
lean = ["AlgebraicGeometry.picardPresheaf"]
+++
For a [morphism of schemes](stacks:01IJ) $f:C\to S$, let

$$
\operatorname{Pic}_{C/S}
=\bigl(T\longmapsto
\operatorname{Pic}(C_T)/f_T^*\operatorname{Pic}(T)\bigr)^{\mathrm{fppf}}.
$$

Here $C_T=C\times_ST$, and the superscript denotes sheafification on
the big fppf [site](stacks:00VH) of $S$. When this functor is represented by
a [scheme](stacks:01IJ), we call the representing [scheme](stacks:01IJ) the *Picard scheme*.
