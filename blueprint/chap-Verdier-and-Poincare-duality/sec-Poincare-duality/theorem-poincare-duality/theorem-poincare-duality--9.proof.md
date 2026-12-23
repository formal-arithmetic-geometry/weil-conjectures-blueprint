+++
kind = "proof"
of = "theorem-poincare-duality--9"
order = 857017
uses = ["proposition-sp-unique-adjoint--1", "definition-perfect-pairing--1", "theorem-poincare-duality--6"]
+++
For a map $A\to A'$ of finite coefficient rings, the pairing is the composite of cup product, evaluation, the purity map $\gamma_{a_X}$ and the trace. Tensor, internal Hom and both direct images commute with the coefficient comparisons by Proposition [proposition-six-operations-change-coefficients], and purity and trace do so by clauses [proposition-compatibility-purity-change-coefficients--1] and [proposition-compatibility-purity-change-coefficients--2]. Applying these compatibilities to each factor transports the composite to $\beta_{K_{A'}}$, including its adjoint.

For $\ell$-adic coefficients we use scalar extension. Over $\mathcal O_E$ the source and target of the adjoint of $\beta_K$ are derived complete, so this adjoint is the isomorphism of derived complete complexes determined by its reductions modulo $\ell^n$, which by the finite case are the adjoints of the pairings $\beta_{K/\ell^n}$. Inverting $\ell$ and extending scalars along $E\subset L$, integrally and rationally, carry it to the corresponding isomorphisms over $E$, $\mathcal O_L$ and $L$, and $\overline{\mathbf Q}_\ell$ is reached from $\mathbf Z_\ell$ in the same way. The purity maps match under these scalar extensions: for a finite extension $E\subset L$ we have $\gamma_{a_X,\mathcal O_E}(\mathcal O_E)\otimes_{\mathcal O_E}\mathcal O_L=\gamma_{a_X,\mathcal O_L}(\mathcal O_L)$ by uniqueness of the integral lift, since both reduce modulo $\ell^n$ to the finite diagonal orientations (9.17), and with the tensor map $\mu$ this gives the cases $\mathcal O_E\to\mathcal O_L$, $E\to L$ and $E\to\overline{\mathbf Q}_\ell$.

*Source:* the proof of Theorem [theorem-poincare-duality].
