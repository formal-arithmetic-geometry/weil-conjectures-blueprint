+++
id = "theorem-riemann-roch-coherent-serre-duality"
kind = "theorem"
title = "Riemann–Roch and coherent Serre duality"
order = 1528
lean = ["AlgebraicGeometry.Scheme.Modules.riemannRoch_serreDuality"]
uses = ["lemma-acyclic-resolutions", "proposition-sp-unique-adjoint", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open"]
+++
For an [invertible sheaf](stacks:01CS) $\mathcal L$ on $C$ we have

$$
\chi(C,\mathcal L)=\deg\mathcal L+1-g,
\qquad
H^1(C,\mathcal L)^\vee
\simeq H^0(C,\omega_{C/k}\otimes\mathcal L^{-1}),
\qquad \deg\omega_{C/k}=2g-2,
\qquad \dim_kH^0(C,\omega_{C/k})=g.
$$

In particular, if
$\deg\mathcal L>2g-2$, then

$$
H^1(C,\mathcal L)=0,
\qquad h^0(C,\mathcal L)=\deg\mathcal L+1-g.
$$
