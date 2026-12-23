+++
id = "prose-09-27"
kind = "hidden"
title = "Field coefficients (2)"
order = 790
+++
Since $f^*(-)(d)[2d]$ is now a right adjoint of [$Rf_{!,E}$](@proposition-construction-independence-rf-shriek), as is [$f^!_E$](@theorem-existence-exceptional-inverse-image),
Proposition [proposition-sp-unique-adjoint] gives an isomorphism
$f^!_E\xrightarrow{\sim}f_E^*(-)(d)[2d]$ compatible with the counits, and we let
$\gamma_{f,E}:f_E^*(-)(d)[2d]\xrightarrow{\sim}f^!_E$ be its inverse.

For $\overline{\mathbf Q}_\ell$ we extend scalars from $\mathbf Z_\ell$. By (9.17) the finite
orientations $\gamma_{f,\mathbf Z/\ell^n}(\mathbf Z/\ell^n_Y)$, obtained from the diagonal, are
compatible with the transition maps. Since $f^!_{\mathbf Z_\ell}\mathbf Z_{\ell,Y}$ is derived
complete, there is a unique morphism
$\mathbf Z_{\ell,X}(d)[2d]\to f^!_{\mathbf Z_\ell}\mathbf Z_{\ell,Y}$ whose reductions modulo
$\ell^n$ are these orientations, namely $\gamma_{f,\mathbf Z_\ell}(\mathbf Z_{\ell,Y})$; we call it
the canonical integral orientation. Its extension of scalars along
$\mathbf Z_\ell\to\overline{\mathbf Q}_\ell$, followed by the change-of-coefficients isomorphism for
[$f^!$](@theorem-existence-exceptional-inverse-image) (Lemma [lemma-change-coefficients-exceptional-inverse-image]), is an isomorphism

$$
\gamma_{f,\overline{\mathbf Q}_\ell}(\overline{\mathbf Q}_{\ell,Y}):
\overline{\mathbf Q}_{\ell,X}(d)[2d]\xrightarrow{\sim}f^!_{\overline{\mathbf Q}_\ell}\overline{\mathbf Q}_{\ell,Y}.
$$

Here $\Dbc(X,\overline{\mathbf Q}_\ell)$ consists of modules over $\overline{\mathbf Q}_\ell$ itself, so no
colimit over finite extensions of $\mathbf Q_\ell$ and no compatibility between them is
needed. For general $K$ we put $\omega_f=f^!_{\overline{\mathbf Q}_\ell}\overline{\mathbf Q}_{\ell,Y}$ and let
$\gamma_{f,\overline{\mathbf Q}_\ell}(K)$ be the composite

$$
f^*K(d)[2d]\simeq f^*K\otimes^{\mathbf L}\overline{\mathbf Q}_{\ell,X}(d)[2d]
\xrightarrow{\ \mathrm{id}\otimes\gamma_{f,\overline{\mathbf Q}_\ell}(\overline{\mathbf Q}_{\ell,Y})\ }
f^*K\otimes^{\mathbf L}\omega_f\xrightarrow{\ \mu_K\ }f^!K
$$

with the tensor map $\mu_K$ of (9.4). The map $\mu_K$ is built from the
projection formula and the counit, so by
Proposition [proposition-isomorphisms-reduce-finite-coefficients] it is an isomorphism
because it is one with finite coefficients
(Proposition [proposition-exceptional-inverse-image-smooth-morphism](2)). Hence
$\gamma_{f,\overline{\mathbf Q}_\ell}(K)$ is an isomorphism, natural in $K$.
