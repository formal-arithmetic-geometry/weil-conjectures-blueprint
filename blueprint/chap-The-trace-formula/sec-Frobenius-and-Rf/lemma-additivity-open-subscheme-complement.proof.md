+++
kind = "proof"
of = "lemma-additivity-open-subscheme-complement"
order = 1004
uses = ["proposition-etale-implications", "proposition-pro-etale-coverings", "lemma-extremally-disconnected-covers", "proposition-pro-etale-affines-form-basis", "proposition-pro-etale-site-separably-closed", "lemma-naturality-pasting-comparison", "proposition-construction-independence-rf-shriek", "proposition-composition-base-change-rf-shriek", "theorem-f-shriek-ell-adic-coefficients", "proposition-sp-unique-adjoint", "lemma-perfect-complexes-geometric-point", "proposition-properties-trace", "theorem-nagata-s-compactification-theorem", "lemma-passing-schematic-closure"]
+++
The four induced correspondences come from base change, and $R\Gamma_c$
of the [localization triangle](@proposition-extension-zero-restriction-closed-subscheme) is a two-step filtered object with an
endomorphism, on which traces add.

Since Frobenius preserves opens defined over the finite field, its
square with $j$ is cartesian, and by base change we get the correspondences on
$j^*K$ and $j_!j^*K$. The Frobenius square of the closed complement, however, is cartesian only after passing to reductions, and we obtain the
correspondences on $i^*K$ and $Ri_*i^*K$ from
Lemma [lemma-comparison-via-relative-frobenius](1)–(2) and nilpotent invariance.
We then apply the functorial [localization triangle](@proposition-extension-zero-restriction-closed-subscheme) $j_!j^*K\to K\to Ri_*i^*K$
to the [Frobenius correspondence](@definition-frobenius-correspondences-their-operators) and take [direct images with
compact support](@proposition-construction-independence-rf-shriek). Since the triangle is functorial, the [Frobenius
correspondence](@definition-frobenius-correspondences-their-operators) becomes an endomorphism of a two-step filtered object, and hence
the traces add by Proposition [proposition-properties-trace].
With coefficients $\overline{\mathbf Q}_\ell$, the case of the formalisation, no filtration is needed:
over a field the trace is additive for every endomorphism of a [distinguished triangle](stacks:0145) of
[perfect complexes](stacks:0657) that commutes with all three maps, including the connecting map, and
$R\Gamma_c$ of the [localization triangle](@proposition-extension-zero-restriction-closed-subscheme) with the induced endomorphisms is such a triangle.
Finally, Lemma [lemma-comparison-via-relative-frobenius](3) for $j$ and $i$ identifies the
endomorphisms [$T_{c_m}$](@definition-frobenius-correspondences-their-operators) of the cohomology of $j_!j^*K$ and $Ri_*i^*K$ with those on $U$ and
$Z$.
