+++
kind = "proof"
of = "lemma-acyclicity-pulled-back-injectives"
order = 121
uses = ["definition-ind-etale-pro-etale-weakly", "proposition-etale-implications", "lemma-stability", "proposition-topos-functoriality", "proposition-pro-etale-affines-form-basis", "theorem-classical-sheaves-essential-image"]
+++
The sheaf [$R^q\nu_{X,*}\nu_X^*I$](@proposition-comparison-morphism-inverse-image) is associated to
$V\mapsto H^q(V_{\mathrm{pro}\acute{e}t},\nu_X^*I)$, so it suffices to show that
positive cohomology vanishes on [affine](stacks:01HW) [étale](stacks:02GI) objects $V$. The
restriction of $I$ to $V_{\acute{e}t}$ is injective, since restriction has an
exact left adjoint, namely [extension by zero](stacks:03S3). Hence we may assume $X$ [affine](stacks:01HW).
By Theorem [theorem-pro-etale-refinements-weakly-etale], every [pro-étale covering](@definition-small-pro-etale-site) of
an [affine](stacks:01HW) object is refined by a finite covering by affines that are
[ind-étale](@definition-ind-etale-pro-etale-weakly) over it. By the Čech acyclicity criterion for a basis,
it therefore suffices to show that the Čech complexes of [$\nu_X^*I$](@proposition-comparison-morphism-inverse-image)
for such coverings have no positive cohomology.

As in [Stacks, [099U](https://stacks.math.columbia.edu/tag/099U)], we claim that the Čech complex of such a covering is a
filtered colimit of Čech complexes of [étale](stacks:02GI) coverings. Write each
covering map as an inverse limit of [affine](stacks:01S6) [étale](stacks:02GI) maps
over the object being covered. By (2.6), the
Čech complex of the covering is the filtered colimit of the
Čech complexes of these étale approximations. Each finitely
presented approximation descends to a common étale stage over the
base, becomes a covering after increasing that stage, and its nerve
descends by taking [fibre products](stacks:01JP). Each augmented Čech complex at
a finite stage is obtained by applying $\Hom(-,I)$ to the exact augmented
complex of free sheaves of $\Lambda$-modules on the nerve, so it has no
positive cohomology because $I$ is injective. Filtered colimits are exact, so the same holds for the
[pro-étale covering](@definition-small-pro-etale-site), and the criterion implies the required vanishing.
