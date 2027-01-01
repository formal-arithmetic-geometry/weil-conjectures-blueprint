+++
kind = "proof"
of = "lemma-extension-scalars-preserves-dctf"
order = 635
uses = ["proposition-etale-implications", "proposition-pro-etale-coverings", "definition-w-local-w-strictly-local", "theorem-existence-contractible-covers", "lemma-w-contractible-affines-projective", "definition-weak-contractibility", "theorem-classical-sheaves-essential-image", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-flat-models-generators"]
+++
An object that is locally $\Lambda_S\otimes P$ on a stratum $S$, with $P$
perfect, remains of this form after derived extension of scalars, since
$P\otimes^{\mathbf L}_\Lambda\Lambda'$ is a perfect $\Lambda'$-complex.
Moreover, extension of scalars commutes with [extension by zero](stacks:03S3) and with
finite cones. Every object of [$D^b_{\mathrm{ctf}}(X,\Lambda)$](@definition-constructible-sheaves) is built from such objects
by [extension by zero](stacks:03S3) from strata and finite cones, and so its extension of
scalars lies in [$D^b_{\mathrm{ctf}}(X,\Lambda')$](@definition-constructible-sheaves).
