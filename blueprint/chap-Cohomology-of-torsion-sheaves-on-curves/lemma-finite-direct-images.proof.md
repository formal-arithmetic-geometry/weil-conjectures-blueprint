+++
kind = "proof"
of = "lemma-finite-direct-images"
order = 1573
+++
Over a strict localization the source splits into [strictly henselian](stacks:04GF) local
pieces, and on such a piece taking sections is the same as taking a stalk.

After base change to the [strict henselization](stacks:04GQ) of $W$ at $\bar w$, the [finite](stacks:01WH)
[scheme](stacks:01IJ) $V$ becomes a finite disjoint union of [strictly henselian](stacks:04GF) local [schemes](stacks:01IJ).
On each such local [scheme](stacks:01IJ), the sections of an étale sheaf are its stalk at
the closed [geometric point](stacks:03PO). Indeed, every [étale](stacks:02GI) neighbourhood of that
point admits a section, so a germ extends to a global section, and two
sections with the same germ agree after pulling back along such a section. In
particular, taking sections is exact on abelian sheaves. Combining this with
the description of stalks of direct images via strict localizations
[Stacks, [03QP](https://stacks.math.columbia.edu/tag/03QP)], we obtain the displayed formula.
Since geometric stalks are conservative and finite products of abelian groups
are exact, $u_*$ is exact. The same argument applies to sheaves of modules.
