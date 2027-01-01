+++
kind = "proof"
of = "proposition-cartier-s-theorem"
order = 1723
+++
We first show, using translations, that the [reduced](stacks:01J0) [subscheme](stacks:01IO)
$G_{\mathrm{red}}$ is a [smooth](stacks:01V5) [group scheme](stacks:022S). It then suffices to show
that $G$ has the same tangent space at $1$ as $G_{\mathrm{red}}$, that
is, that nilpotent functions at $1$ lie in $\mathfrak m^2$, and this is
where we divide by an integer.

*Step 1: $G_{\mathrm{red}}$ is a [smooth](stacks:01V5) subgroup [scheme](stacks:01IJ) of $G$.*
Multiplication and inversion restrict to $G_{\mathrm{red}}$. This is
because products of [reduced](stacks:01J0) [schemes](stacks:01IJ) [of finite type](stacks:01T1) over the perfect
field $\Omega$ are [reduced](stacks:01J0) [Stacks, [035Z](https://stacks.math.columbia.edu/tag/035Z)], and a morphism from a
[reduced](stacks:01J0) [scheme](stacks:01IJ) to $G$ factors through $G_{\mathrm{red}}$. The [reduced](stacks:01J0) [scheme](stacks:01IJ)
$G_{\mathrm{red}}$ contains a dense
[smooth](stacks:01V5) [open subscheme](stacks:01IO) [Stacks, [056V](https://stacks.math.columbia.edu/tag/056V)]. It is [smooth](stacks:01V5) everywhere, since a
translation moves a closed point of this open to any other closed point of
$G_{\mathrm{red}}$.

*Step 2: nilpotent functions at $1$ lie in $\mathfrak m^2$.* Let
$R=\mathcal O_{G,1}$, with maximal ideal $\mathfrak m$ and nilradical
$I$, and let $\widehat R$ be its completion. At the point $(1,1)$ the
multiplication induces a continuous comultiplication

$$
\Delta:\widehat R\longrightarrow
\widehat R\,\widehat\otimes_\Omega\widehat R.
$$

The counit is evaluation at $1$, and composing $\Delta$ with evaluation at $1$
in either factor gives the identity (the counit identities), because $1$ is a
two-sided unit for the group law.
We claim that $I\subseteq\mathfrak m^2$.
As completion is [faithfully flat](stacks:00HB), it suffices to prove that every
nilpotent $b\in\widehat R$ lies in $\widehat{\mathfrak m}^{\,2}$.
Suppose that $b\notin\widehat{\mathfrak m}^{\,2}$, and let $n\ge2$ be
the least integer with $b^n=0$. By the counit identities,

$$
\Delta(b)=b\otimes1+1\otimes b+w,
\qquad
w\in\widehat{\mathfrak m}\,\widehat\otimes_\Omega
\widehat{\mathfrak m}.
$$

Now reduce the second factor modulo $\widehat{\mathfrak m}^{\,2}$. Every
term in the binomial expansion of $\Delta(b)^n$ with at least two
factors from $1\otimes b+w$ vanishes, because
$1\otimes b+w$ has its second factor in $\widehat{\mathfrak m}$, and as $b^n=0$
we are left with

$$
n b^{n-1}\otimes b+n(b^{n-1}\otimes1)w=0.
$$

If we now also reduce the first factor modulo
$b^{n-1}\widehat{\mathfrak m}$, the second term vanishes, and we get

$$
n\,\overline{b^{n-1}}\otimes\overline b=0
\quad\text{in}\quad
(\widehat R/b^{n-1}\widehat{\mathfrak m})
\otimes_\Omega(\widehat R/\widehat{\mathfrak m}^{\,2}).
$$

This identity is impossible, which proves the claim. Indeed, the class
$\overline{b^{n-1}}$ is nonzero by Nakayama's lemma, because the module
$(b^{n-1})$ is nonzero by the choice of $n$. The class $\overline b$ is
nonzero by assumption. A tensor product of nonzero vectors over a field
is nonzero, and $n\ne0$ in characteristic zero.

*Step 3: $G$ is [smooth](stacks:01V5).* The [schemes](stacks:01IJ) $G$ and $G_{\mathrm{red}}$ have the
same cotangent space at $1$. Indeed, by Step 2 the kernel of
$\mathfrak m/\mathfrak m^2\to(\mathfrak m/I)/(\mathfrak m/I)^2$ is
$(I+\mathfrak m^2)/\mathfrak m^2=0$. They also have the same local
dimension at $1$, because a nilpotent ideal does not change the
underlying space. As the [local ring](stacks:07BI) $R/I$ of $G_{\mathrm{red}}$ at $1$
is regular by Step 1, we get

$$
\dim_\Omega\mathfrak m/\mathfrak m^2=\dim R,
$$

so $R$ is regular, and in particular a domain [Stacks, [00NP](https://stacks.math.columbia.edu/tag/00NP)].
By translation the [local rings](stacks:07BI) of $G$ at all closed points are
regular. Since $\Omega$ is perfect, $G$ is [smooth](stacks:01V5) at every closed point.
The nonsmooth locus is closed and contains no closed point, and hence it
is empty. Being [smooth](stacks:01V5), $G$ is [reduced](stacks:01J0), and its tangent
space at $1$ has dimension $\dim G$. Finally, the open subgroup $G^\circ$ has the
same tangent space at $1$.
