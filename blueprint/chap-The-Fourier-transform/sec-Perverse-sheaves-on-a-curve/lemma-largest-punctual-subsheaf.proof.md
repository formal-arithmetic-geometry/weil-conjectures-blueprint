+++
kind = "proof"
of = "lemma-largest-punctual-subsheaf"
order = 1249
+++
Let $L$ be a [lisse](@definition-lisse-sheaves) sheaf. For a [geometric point](stacks:03PO) $\bar x$ and a
geometric [generic point](stacks:004X) $\bar\eta$ specializing to it, the
generization map $L_{\bar x}\to L_{\bar\eta}$ is injective. Indeed, for a
sheaf defined over a finite extension $E$ of $\mathbf Q_\ell$, this holds for the
[finite locally constant](stacks:093Q) reductions of the [lattice](@definition-lattice) in
Proposition [proposition-lattices-representations-normal-scheme], and we pass to
the inverse limit, invert the [uniformizer](stacks:09DZ) and extend scalars. Now a
[punctual](@definition-punctual-sheaf) subsheaf $G\subset L$ has $G_{\bar\eta}=0$, and since the
generization maps of $G$ and $L$ are compatible, $G_{\bar x}=0$.

Now let $F$ and $U$ be as in the statement. The sheaf $F_{\rm p}$ is
supported on the finite set $C\setminus U$, hence [punctual](@definition-punctual-sheaf). Conversely, a
[punctual](@definition-punctual-sheaf) subsheaf $G$ of $F$ restricts to a [punctual](@definition-punctual-sheaf) subsheaf of the
[lisse](@definition-lisse-sheaves) sheaf $j^*F$, hence to zero. Since its map to $j_*j^*F$ is adjoint to
$j^*G\to j^*F$, this map vanishes, and $G\subset F_{\rm p}$. Finally,
$j_*j^*F$ has no nonzero [punctual](@definition-punctual-sheaf) subsheaf. Indeed, if
$H\subset j_*j^*F$ is [punctual](@definition-punctual-sheaf), then $j^*H=0$, and the inclusion is zero
since $\Hom(H,j_*j^*F)=\Hom(j^*H,j^*F)=0$. As $F/F_{\rm p}$ embeds in
$j_*j^*F$, it has no nonzero [punctual](@definition-punctual-sheaf) subsheaf either.
