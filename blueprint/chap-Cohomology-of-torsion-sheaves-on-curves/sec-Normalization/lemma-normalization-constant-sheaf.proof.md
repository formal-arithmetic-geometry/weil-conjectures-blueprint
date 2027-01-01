+++
kind = "proof"
of = "lemma-normalization-constant-sheaf"
order = 1606
uses = ["definition-underived-base-change-map", "lemma-acyclic-resolutions", "lemma-finite-morphisms", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-finite-direct-images"]
+++
The map is computed on stalks by the [formula for stalks of finite direct
images](@lemma-finite-direct-images), and the cokernel has finite support because $\pi$ is an
isomorphism away from finitely many points. Compatibility with field
extension holds because [normalization](stacks:035N) commutes with [algebraically
closed](stacks:09GQ) extension.

[Normalization](stacks:035N) is [finite](stacks:01WH) for [reduced](stacks:01J0) [schemes](stacks:01IJ) [of finite type](stacks:01T1) over a
field.  On each one-dimensional component, its [normal](stacks:033I) model is [regular](stacks:02IS),
hence [smooth](stacks:01V5) over the perfect field, while the isolated components of
dimension zero are [reduced](stacks:01J0) points, that is, copies of the spectrum of the
ground field.  Since the [normalization](stacks:035N) is an
isomorphism over a dense open of each component, the locus
where it is not an isomorphism is finite.

By the calculation of stalks in Lemma [lemma-finite-direct-images], the
displayed map at a [geometric point](stacks:03PO) is the diagonal $M\to M^b$, with
$b\geq1$, so its kernel is zero and its cokernel has the asserted
form.  Where $\pi$ is an isomorphism we have $b=1$ and the cokernel
vanishes; hence the cokernel is supported on the finite locus found above.

After [algebraically closed](stacks:09GQ) extension, the [normalization](stacks:035N) remains [smooth](stacks:01V5)
and is a [finite](stacks:01WH) [birational](stacks:01RO) [normal](stacks:033I) model of the [reduced](stacks:01J0) base change,
so it is the [normalization](stacks:035N) of the base change.  [Base change for
finite morphisms](@lemma-finite-morphisms) identifies the fibres and their sets of branches, and
therefore the diagonal maps and their cokernels are obtained by
extension of scalars.
