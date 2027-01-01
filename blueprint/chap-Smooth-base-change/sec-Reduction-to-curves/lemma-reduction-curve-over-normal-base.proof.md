+++
kind = "proof"
of = "lemma-reduction-curve-over-normal-base"
order = 684
uses = ["lemma-cohomology-modules-underlying-abelian", "lemma-acyclic-resolutions", "lemma-injectivity-base-change-map-degree", "lemma-reduction-field", "lemma-integral-changes-source-base", "lemma-finite-direct-images"]
+++
We first simplify the source of the direct image and the coefficients,
then show that the source of the [base change map](@definition-derived-base-change-map) vanishes, and finally
replace the base by a [normal](stacks:033I) one.

By Lemma [lemma-reduction-field] there is a failure with direct image
from the spectrum of a field $\Omega$. Since the map from the spectrum of an
[algebraic closure](stacks:09GS) of $\Omega$ to $\operatorname{Spec}\Omega$ is [integral](stacks:01WH)
and surjective, Lemma [lemma-integral-changes-source-base] allows us
to replace $\Omega$ by an [algebraic closure](stacks:09GS). On this [geometric point](stacks:03PO), a
sheaf of $\mathbf Z/n$-modules is a $\mathbf Z/n$-module, hence a direct
sum of cyclic groups $\mathbf Z/m$ with $m\mid n$. As the [base change map](@definition-derived-base-change-map)
commutes with this direct sum by continuity of qcqs direct images,
base change still fails for some summand $\mathbf Z/m$.

The source of the [base change map](@definition-derived-base-change-map) is the pullback of
$R^qf_*\underline{\mathbf Z/m}$ for $f:\operatorname{Spec}\Omega\to T$, and
we show that it is zero. The stalk of this sheaf at a [geometric point](stacks:03PO)
$\bar t$ of $T$ is the cohomology of
$\operatorname{Spec}\Omega\times_T\operatorname{Spec}\mathcal O^{\mathrm{sh}}_{T,\bar t}$.
This [scheme](stacks:01IJ) is a limit of [étale](stacks:02GI) $\Omega$-[schemes](stacks:01IJ), which, since $\Omega$ is
[algebraically closed](stacks:09GQ), are disjoint unions of copies of
$\operatorname{Spec}\Omega$. By continuity of cohomology the stalk therefore
vanishes for $q\geq1$. As the source of the [base change map](@definition-derived-base-change-map) is zero, the failure
means that the target $R^qh_*\underline{\mathbf Z/m}$ is nonzero.

The extension theorem for covers will require a [normal](stacks:033I) base with
[algebraically closed](stacks:09GQ) fraction field.
If the base is $\operatorname{Spec}B$, we replace it by
$\operatorname{Spec}R$, where $R$ is the [integral closure](stacks:00GP) in $\Omega$ of the
image of $B$. This is allowed, because the morphism $\operatorname{Spec}\Omega\to\operatorname{Spec}B$
factors through $\operatorname{Spec}R$, and $\operatorname{Spec}R\to\operatorname{Spec}B$
is [integral](stacks:01WH), so the failure persists by
Lemma [lemma-integral-changes-source-base].
Moreover, the fraction field $L$ of $R$ is the [algebraic closure](stacks:09GS) of
$\operatorname{Frac}(\operatorname{im}(B\to \Omega))$ in $\Omega$, hence
[algebraically closed](stacks:09GQ), although in general $\Omega/L$ is transcendental. We
are now in the situation of [Stacks, [0F08](https://stacks.math.columbia.edu/tag/0F08)].
