# The XY fixed point · Dynamical universality in two dimensions

Three preliminary manuscripts · 28 December 2026

## Manuscripts

We used AI throughout this project to develop the mathematical arguments and write the three manuscripts. We are sharing these drafts while we check the proofs.

- **Paper I** · The critical planar rotor model · [PDF](pdf/XY_I.pdf) · [LaTeX](tex/XY_I.tex)
- **Paper II** · Scaling limits of the two-component $\Phi^4_2$ field · [PDF](pdf/XY_II.pdf) · [LaTeX](tex/XY_II.tex)
- **Paper III** · Dynamical universality · [PDF](pdf/XY_III.pdf) · [LaTeX](tex/XY_III.tex)

Each LaTeX file contains its own figures and bibliography. [Compilation instructions](tex/README.md)

## The common scaling limit

At the Berezinskii–Kosterlitz–Thouless (BKT) transition, the planar XY model and the two-component $\Phi^4_2$ field have the same scaling limit at a fixed time. The main result of the series is that the agreement persists for the entire evolution started in equilibrium. A single choice of time unit for each dynamics works for all observables.

We call the common stationary Markov process the *XY fixed point*. To construct it, let $H$ solve the additive stochastic heat equation

```math
\partial_t H=\Delta H+\sqrt{\pi}\,\dot W
```

on the plane, where $\dot W$ is real space-time white noise independent of the initial field. The initial field $H_0$ is a Gaussian free field with covariance $\frac{1}{4}\log(1/|x-y|)$ on mean-zero tests. An independent uniform angle fixes its additive constant modulo $2\pi$. The heat equation carries this same angle through time.

The spin $S_t$ is the renormalized imaginary exponential of $H_t$. Its normalization gives the equal-time two-point function $|x-y|^{-1/4}$. Proposition 2.1 of Paper III gives the two-point function at different times as well. With $K(x)=\log(1/|x|)$ and $P_t=e^{t\Delta}$,

```math
\mathbb E\big[S_t(x)\overline{S_u(y)}\big]
=\exp\!\left(\frac{1}{4}(P_{|t-u|}K)(x-y)\right).
```

The figure compares the XY and KPZ scaling limits at a single time (top) and as processes (bottom). The diagonal arrows in each panel lead to a common limit. SRW denotes simple random walk.

![XY and KPZ scaling limits. The two XY systems converge to the imaginary exponential at one time and to the XY fixed point under diffusive time scaling.](figures/xy-kpz.png)

## A line of dynamical fixed points

The XY model has a dynamical fixed point at every inverse temperature $\beta\geq\beta_c$. What distinguishes the BKT transition is that all the models in this series select the same endpoint of the family there.

The natural parameter for this family is the spin correlation exponent $\eta=1/(2\pi h)$, where $h$ is the stiffness. For $0<\eta\leq 1/4$, let $S^\eta$ be the normalized imaginary exponential of the stationary Gaussian phase $H^\eta$ solving

```math
\partial_t H^\eta=\Delta H^\eta+\sqrt{4\pi\eta}\,\dot W.
```

Proposition 2.1 of Paper III gives the fixed-point property. For every $r>0$,

```math
\left(r^{\eta/2}S^\eta_{r^2t}(r\,\cdot)\right)_{t\geq 0}
\ \overset{\mathrm{law}}{=}\,
\left(S^\eta_t\right)_{t\geq 0}.
```

The dynamical exponent is $z=2$ along the entire line. The scaling dimension of the spin varies with $\eta$ and equals $\eta/2$. One can distinguish two members of the family at a single time, since their two-point functions have different powers of distance,

```math
\mathbb E\big[S^\eta_t(x)\overline{S^\eta_t(y)}\big]=|x-y|^{-\eta}.
```

Theorem 1.1 of Paper III shows that the XY model and the two-component $\Phi^4_2$ field converge to the same process whenever their stiffnesses agree, after normalizing the magnetization and choosing a time unit for each dynamics. At their respective transitions, both have $h=2/\pi$. This gives $\eta=1/4$ and the process $S^{1/4}$ that we call the *XY fixed point*.

## Paper I · The critical planar rotor model

For the nearest-neighbour XY model on the square lattice, let $\beta_c$ be the first inverse temperature at which the susceptibility is infinite. We measure the stiffness $h$ by imposing a twist across a square and taking the curvature of the free energy at zero twist. Theorem 1.1 gives the universal jump

```math
h(\beta)=0\quad(\beta<\beta_c),\qquad
h(\beta_c)=\frac{2}{\pi}.
```

For $\beta\geq\beta_c$, the stiffness determines the spin correlation exponent $\eta=1/(2\pi h)$. Write $G(x)=\mathbb E[\sigma_x\overline{\sigma_0}]$ and $p(n)=G((n,0))$. For any sequence of lattice points with $|x_n|/n\to r>0$,

```math
\frac{G(x_n)}{p(n)}\longrightarrow r^{-\eta}.
```

At criticality $\eta=1/4$. The ratio limit leaves open the slowly varying factor in $p(n)$. The proof relates the stiffness to the fluctuations of a dual integer-valued height function. A transfer operator on a cylinder then identifies the law of the limiting spin field.

## Paper II · The two-component field

At short distances the two components of the quartic field behave like two independent massive free fields. In the scaling limit throughout the phase of infinite susceptibility, one massless Gaussian phase and a uniform angle determine both components.

For every coupling $\lambda>0$, Theorem 1.1 constructs the plane field by periodic approximation and identifies a finite mass threshold $b_c(\lambda)$. The susceptibility is infinite exactly when $b\leq b_c(\lambda)$. At the threshold the stiffness is $2/\pi$, and the normalized field converges to the same spin field as in Paper I, with convergence of all joint moments on smooth tests.

A variational estimate bounds the infrared central charge strictly below $9/5$. The Virasoro relations leave a finite list of possible corrections to the spin exponent. Sections 25–28 exclude the nonzero corrections using spin correlations and a perturbation of just one component.

Theorem 1.2 gives a second identity throughout the phase of infinite susceptibility. If $-4Q$ denotes the centred trace of the stress tensor, then

```math
\int_{\mathbb R^2}|x|^2\,\mathbb E[Q(0)Q(x)]\,dx=\frac{1}{48\pi}.
```

## Paper III · Dynamical universality

Theorem 1.1 treats angular diffusion and reversible single-site updates of the XY model, including heat bath and Metropolis, as well as stochastic quantization of the two-component field. At criticality the paths converge in $C([0,T],H^{-s}_{\mathrm{loc}}(\mathbb R^2;\mathbb C))$ for every $s>1/8$, with linear interpolation for jump dynamics. The rescaled Dirichlet forms converge in the sense of Mosco.

Why does a single time constant suffice? The gradients of microscopic observables give a probability distribution of relaxation rates in each spatial direction. By applying a magnetic field at the middle of three observation times, we show that all these distributions concentrate at the same rate.

Theorem 5.1 and Corollary 5.2 extend the result to planar rotator networks, including the Villain model, and to reversible single-site dynamics of the cosine clock model. For the clocks, fix a finite $B$ above the XY critical inverse temperature and take $q$ even and sufficiently large depending on $B$. The result holds for $\beta_c(q)\leq\beta\leq B$, with $q$ fixed as the observation scale tends to infinity.

## How the scaling works

Let $M_t$ denote the XY spin field, constant on unit cells, or the complex field $\Phi_t^1+i\Phi_t^2$. At criticality the equilibrium two-point function fixes the normalization $N(R)$ of the total magnetization. For every $r>0$,

```math
\frac{N(rR)}{N(R)}\longrightarrow r^{15/8}.
```

Thus the magnetization normalization can contain a slowly varying factor. The time scale is exactly diffusive, with dynamical critical exponent $z=2$. For any finite collection of times and smooth compactly supported tests $f$, we have joint convergence

```math
\frac{M_{R^2t}\big(f(\cdot/R)\big)}{N(R)}
\ \Longrightarrow\ S_{c_t t}(f)
\qquad (R\to\infty).
```

The constant $c_t>0$ depends on the dynamics and is independent of $t$. Corollary 14.3 of Paper III gives a way to measure it. Fix a nonzero real test and record the first time its normalized autocorrelation falls to one half. Doubling the observation length asymptotically multiplies this time by four. Once this decay time fixes the time unit, the same conversion applies to every test and every correlation level.

## Project Initiators

[Hong-Bin Chen](https://hbchen-math.github.io/) · [Wei Wu](https://sites.google.com/view/weiwu-nyushanghai) · [Fanhao Kong](https://arxiv.org/search/math?query=Kong%2C+Fanhao&searchtype=author)

Authorship of any future paper remains open.

We warmly welcome anyone who would like to join us in working through these manuscripts. If you have a question about a particular step, spot a gap, or see a simpler argument, please open an issue here. Even a careful reading of a single lemma would be a valuable contribution.
