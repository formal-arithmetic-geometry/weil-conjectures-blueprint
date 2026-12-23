+++
kind = "proof"
of = "proposition-compatibility-purity-base-change--1"
order = 798003
uses = ["definition-derived-base-change-map", "proposition-forgetting-supports-composition", "definition-small-pro-etale-site--1", "definition-underived-base-change-map--1", "definition-derived-base-change-map--1", "lemma-naturality-pasting-comparison--2", "definition-torsion-sheaves--1", "definition-torsion-sheaves--3", "lemma-acyclic-resolutions--1", "theorem-cohomology-curves--1", "theorem-cohomology-curves--2", "lemma-finiteness-small-etale-topoi--2", "proposition-proper-base-change-projective-line--1", "theorem-proper-base-change-classical-pro--1", "theorem-proper-base-change-classical-pro--2", "proposition-construction-independence-rf-shriek--7", "proposition-composition-base-change-rf-shriek--4", "proposition-forgetting-supports-composition--1", "proposition-forgetting-supports-composition--2", "proposition-forgetting-supports-composition--3", "definition-exceptional-base-change-finite--1", "proposition-exceptional-inverse-image-smooth-morphism--4", "proposition-exceptional-inverse-image-smooth-morphism--6", "proposition-exceptional-inverse-image-smooth-morphism--8", "proposition-relative-dualizing-complex--1", "proposition-sp-unique-adjoint--1", "definition-compactification-refinement--3", "lemma-schematic-closure-uniqueness--1", "lemma-schematic-closure-uniqueness--2", "lemma-uniqueness-maps-dense-open--1", "definition-relative-picard-functor--2", "lemma-finite-direct-images--1", "lemma-finite-direct-images--2", "lemma-finite-morphisms-cohomology--2"]
+++
Take the finite ring $A$; in the orientation and transpose arguments below use the finite-level maps. No inverse limit is required in this case.

The map $\gamma_f$ has two factors, the orientation of $\omega_f$ and the
map (9.4). We show that each commutes with base
change. For the orientation this is a local statement about rank one
sheaves, and it follows from the naturality of the deformation to the
normal bundle. For (9.4) we compare transposes under the
adjunction for $f'$.

For a finite ring $A$ we compare the orientations and the maps
(9.4) directly with coefficients in $A$, and for
$\mathcal O_E$ we compare the maps on towers $\gamma_{f,\bullet}$ of
(9.19) and apply $R\varprojlim$. The cases $E$ and
$\overline{\mathbf Q}_\ell$ follow, since
$\gamma_{f,E}$ and $\gamma_{f,\overline{\mathbf Q}_\ell}$ are obtained from
$\gamma_{f,\mathcal O_E}$ by inverting $\ell$ and, at the unit, by extension of scalars along
$\mathbf Z_\ell\to\overline{\mathbf Q}_\ell$, followed by the tensor map $\mu_{f,K}$.
We write out the calculation for towers; dropping the index $\bullet$
gives the calculation at finite level. The map $\gamma_{f,\bullet}$ is the composite of
the orientation
$(\mathcal O_{E,X}/\ell^\bullet)(d)[2d]\xrightarrow{\sim}\omega_{f,\bullet}$
and the map
$f_\bullet^*K_\bullet\otimes\omega_{f,\bullet}\to f_\bullet^!K_\bullet$
for $K_\bullet=\operatorname{red}_YK$.

*Orientation.* After removing the shift $[2d]$, the two orientations
to be compared are maps between sheaves of towers of rank one in degree
zero. Maps between sheaves form a sheaf, and a map of sheaves of towers is
a compatible family of maps of sheaves. Hence equality may be tested
locally on $X'$ and at each level $n$. At a fixed level, the diagonal, its
normal bundle, the deformation to the normal bundle and the trace map of
vector bundles all commute with base change
(Lemma [lemma-naturality-under-base-change-etale](1)). Therefore so
does the orientation built from them.

*The map $f^*K\otimes\omega_f\to f^!K$.* This factor is not a map of
sheaves, so we cannot compare the two maps locally. However, a map into
$f'^!_\bullet g^*K_\bullet$ is determined by its transpose under the adjunction
on towers for $f'$. By the definition of $e_{f,\bullet}$, the transpose of the
pulled-back map (9.4) for $f$ is the pulled-back counit
for $f$, preceded by
the map of the projection formula. Since the projection formula is natural
under pullback, the transpose of the map for $f'$ is the same
composite, as in the counit calculation in the proof of
Proposition [proposition-exceptional-inverse-image-smooth-morphism](3), carried out with towers.

*Source:* the proof of Proposition [proposition-compatibility-purity-base-change].
