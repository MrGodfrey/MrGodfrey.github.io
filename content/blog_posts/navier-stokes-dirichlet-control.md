---
title: Can One Scalar Control Steer a Fluid?
slug: navier-stokes-dirichlet-control
template: paper_post
date: '2026-12-15'
lang: en
math: true
listed: true
excerpt: A pump can push only perpendicular to the wall. How can it correct a flow that is moving sideways? The answer lies in what survives when a fast oscillation is averaged over time.
kicker: Paper Notes
cover:
  image: /img/blog/navier-stokes-dirichlet-control.png
  alt: Two ribbons of fine blue and teal lines curl into different eddies, meet at a copper point, and continue along a single path.
---

Imagine watching two films of a fluid in the same vessel. In the first, the fluid evolves freely. In the second, it starts with a completely different velocity field, and you can pump fluid in and out through a small patch of the wall. Pick a time in the first film. Can you arrange for the two films to agree from that frame onward, even if you pick a frame very close to the beginning?

There is a catch. The pump can move fluid only perpendicular to the wall. You cannot drag it sideways.

In joint work with Jiajiang Liao, Qi Lü and Ping Zhang, we prove that the answer is yes for the incompressible Navier–Stokes equations in smooth bounded domains in two and three dimensions. In the picture above, each point on a curve stands for a whole velocity field. The copper dot marks the moment the two flows agree.

## What one scalar can do

Write $\bar u$ for a prescribed free Leray–Hopf solution on $[0,T]$. Given any $0<\tau<T$ and any admissible initial velocity of finite energy, we construct a controlled solution satisfying

$$
u(t,\cdot)=\bar u(t,\cdot)
\qquad\text{for every } t\in[\tau,T].
$$

There are two ways to do it. At the wall we prescribe $u=g(t,x)\,\mathbf n(x)$ on any nonempty open patch, with zero net flux and no slip elsewhere. Alternatively, we keep the whole wall fixed and apply a force $f=\zeta(t,x)e$ inside any nonempty open region. We can choose the unit vector $e$ in advance, even in three dimensions.

“One scalar” means that the strength can vary with position and time. On the patch, for example, one part can draw fluid in while another lets it out. The direction at each point is fixed. And “arbitrarily short” places no uniform bound on the strength of the control as the available time shrinks.

## A round trip that changes the flow

First give ourselves a force with every component available inside a small region. How can we correct an error far outside that region?

The return method reverses the question. We construct an auxiliary flow that carries each part of the error through the control region in turn. Think of a small patch of initial data outlined in ink. When the patch passes through the region, we can cancel the part of the discrepancy travelling with it. At the end of the trip the auxiliary flow map is the identity. The ink outline would be back where it started, but the error it carried has been corrected.

For the wall problem we first enlarge the vessel across the chosen patch and put the force in the added space. Restricting the resulting flow to the original vessel gives a velocity on the patch. It generally has a sideways component. This brings us back to the pump.

## How a normal motion produces a sideways effect

Try moving a pattern of suction and injection along the wall. Each opening pumps straight in or out, while the pattern itself travels sideways. A thin layer of fluid next to the wall responds to the rapid oscillations.

The key calculation starts with a familiar observation. Over a period, $\cos s$ averages to zero, but $\cos^2 s$ averages to $1/2$. The convection term in Navier–Stokes multiplies a velocity by a velocity gradient. In the thin layer, one such product takes the form

$$
u_{\mathrm{normal}}\,\partial_{\mathbf n}u_{\mathrm{tangential}}.
$$

Both factors can oscillate with zero mean and still have a nonzero mean product. Reversing the direction in which the pattern travels lets us reverse the tangential effect. Section 15 uses this freedom to approximate the missing tangential motion in the outer flow while keeping the actual wall velocity purely normal.

The interior problem has its own obstruction. Imagine pushing vertically in a vessel symmetric about a vertical axis. How do you supply torque around that axis? The leading averaged stress in our construction gives zero torque there. In Section 12 the first boundary-layer correction supplies torque of either sign. A term that looks small is the first one that can do the job.

## When the two films become one

A very small discrepancy would still leave two different films. To remove it we correct the flow on successively shorter time intervals. After each correction we let the fluid evolve freely for a while. An estimate using the adjoint equation shows how much error remains after that wait. The error falls fast enough to compensate for the rising cost of control on shorter intervals.

For the interior force, the corrections fit together into one smooth scalar control supported strictly before $\tau$. We then continue with the prescribed solution itself. This last step matters in three dimensions. We construct a solution with the chosen continuation, without assuming that every weak solution with the same velocity must follow it.

Taking the first film to be a fluid at rest gives a particularly simple consequence. We can bring the second flow to rest by any prescribed positive time.

**Paper.** Jiajiang Liao, Qi Lü, Yu Wang and Ping Zhang, *Small time global controllability of Navier-Stokes equations* (2026). Theorems 1.1 and 1.3 give exact tracking. Theorems 1.2 and 1.4 address approximation at a prescribed final time. The [guide to the Lean proofs](https://github.com/MrGodfrey/NavierStokesDirichletControl/blob/main/notes/AuthorGuide.md) traces each result from its statement to the formal argument.
