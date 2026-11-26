---
title: Deterministic Steering for Stochastic Evolution Equations
slug: samplewise-stochastic-controllability
template: paper_post
date: '2026-11-26'
lang: en
math: true
listed: true
excerpt: A samplewise deterministic trajectory can use future information. Predictable projection and a diffusion control turn it into an adapted trajectory with the same endpoint.
kicker: Paper Notes
cover:
  image: /img/blog/samplewise-stochastic-controllability.png
  alt: A smooth navy curve and an irregular teal curve leave the same starting point and meet again at the same terminal point.
---

Suppose you want a stochastic evolution equation to reach a target at time $T$ that depends on the noise up to $T$. If you freeze one realization of the coefficients and the target, you can try to solve a deterministic control problem for that realization. The control you find may use information from the entire interval. At an earlier time $t$, that information may still be in the future.

In a paper with Qi Lü, we show how to turn such a family of deterministic controlled trajectories into an adapted stochastic trajectory that reaches the same target. The drift control steers the underlying evolution. A separate diffusion control supplies the martingale term that arises when we restrict the trajectory to the information available at each time.

## From a samplewise plan to an adapted trajectory

We consider systems of the form

$$
dX=(\mathcal A X+Bu+f)\,dt+(CX+Dv)\,dW.
$$

Here $u$ controls the drift, $v$ controls the diffusion, and $W$ is a cylindrical Wiener process. We first freeze the sample point and look for a deterministic pair $(\widetilde X,\widetilde u)$ satisfying $\dot{\widetilde X}=\mathcal A\widetilde X+B\widetilde u+f$ with the desired endpoint. This step uses deterministic control theory. It also requires a measurable choice of trajectories with the regularity and square-integrability needed for the lifting.

The lifting conditions the state on the information $\mathcal F_t$ available at time $t$ and uses predictable projection for the drift control. The resulting state and drift control are given by

$$
X(t)=\mathbb E[\widetilde X(t)\mid\mathcal F_t],
\qquad u=\Pi_{U_1}\widetilde u.
$$

At time $T$, the target is already $\mathcal F_T$-measurable, so $X(T)=\widetilde X(T)$. Between the endpoints, conditioning changes as new information arrives. Under the predictable representation property, that change contributes a martingale term $\Sigma\,dW$ to the projected evolution. If $D$ has a uniformly bounded predictable right inverse $R$, we can set

$$
v=R(\Sigma-CX).
$$

Then $CX+Dv=\Sigma$, and the projected state solves the controlled stochastic equation. Each lifted trajectory keeps its terminal value, so exact, null, and mean-square approximate reachability transfer whenever the corresponding deterministic trajectories meet the lifting hypotheses. For a fixed semigroup generator with bounded predictable perturbations on its domain, the paper gives quantitative bounds for the lifted state and controls. Projection also preserves fixed closed convex constraints on the state and drift control.

## A Brownian terminal target in one dimension

Take $dX=u\,dt+v\,dW$ on $[0,1]$ and ask for $X(0)=0$ and $X(1)=W(1)$. With a complete sample path in hand, a deterministic plan is $\widetilde X(t)=tW(1)$ and $\widetilde u(t)=W(1)$. Conditioning gives $X(t)=tW(t)$, because $\mathbb E[W(1)\mid\mathcal F_t]=W(t)$.

The Itô product rule gives

$$
d\bigl(tW(t)\bigr)=W(t)\,dt+t\,dW(t).
$$

The two admissible inputs are $u(t)=W(t)$ and $v(t)=t$. The projected trajectory still reaches $W(1)$, and the diffusion input accounts exactly for the newly revealed Brownian increments.

## What the deterministic step supplies

- For stochastic parabolic equations with bounded random zeroth-order coefficients, deterministic null controls give stochastic null controls.
- For a one-dimensional semi-discrete parabolic equation on sufficiently fine uniform grids, a deterministic correction removes the terminal remainder before lifting. The resulting stochastic controls reach zero exactly, with a cost bound independent of the mesh size.
- For a constrained parabolic equation, a deterministic trajectory connects the initial state to a terminal random reference whose drift control has a positive margin inside the box. For sufficiently long times the lifting preserves the drift-control bounds and, from nonnegative initial data, the state's nonnegativity.
- For a stochastic wave equation with a bounded random potential, an internal drift control and diffusion controls acting on the whole domain give exact controllability in the energy space for times above the paper's geometric threshold.

The division of work is useful when choosing a proof strategy. A deterministic control argument supplies the endpoint and trajectory estimates. Measurable selection and the adapted lifting determine when those estimates yield stochastic controls with the same endpoint.

**Paper.** Qi Lü and Yu Wang, *Controllability of Stochastic Evolution Equations via Samplewise Deterministic Controllability of Random-Coefficient Evolution Equations* (2026). Theorem 2.4 and Corollaries 2.5–2.6 give the lifting and endpoint transfer. Sections 3–6 develop the four applications.
