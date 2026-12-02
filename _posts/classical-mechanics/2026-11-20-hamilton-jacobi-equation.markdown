---
layout: post
title: "Hamilton-Jacobi equation"
date: 2026-11-20
katex: true
category-displayed: "Classical mechanics"
category: "classical-mechanics"
excerpt: "In the previous article we discussed canonical transformations and generating functions. In this one we will focus on actually finding transformations that greatly simplify Hamilton's equations and let us integrate the equations of motion."
---

### Deriving the Hamilton-Jacobi equation
It would be really nice if we could find a canonical transformation from the coordinates $(q,p)$ to coordinates $(Q,P)$, where the new coordinates are constant. Then the new hamiltonian would be constant, and we can choose that constant to be $0$ for simplicity:
\$$ \dot{Q}\_i = \frac{\partial \mathcal{K}}{\partial P_i} = 0 \rightarrow Q_i=\beta_i=const.\$$
\$$ \dot{P}\_i = -\frac{\partial \mathcal{K}}{\partial Q_i} = 0 \rightarrow P_i=\alpha_i=const.\$$

As we know from the article on canonical transformations, for any type of generating function, which we will denote by $S$ here, we must have:
\$$ \mathcal{K} = \mathcal{H} + \frac{\partial S}{\partial t} = 0. \$$
Let us choose $S=F_2(q,P,t)$, so that we have
\$$ \mathcal{H} = \mathcal{H}\left(q, \frac{\partial S}{\partial p}, t\right). \$$
We plug this into the earlier expression to get the **Hamilton-Jacobi equation**:
\$$\boxed{ \mathcal{H}\left(q, \frac{\partial S}{\partial q}, t\right) + \frac{\partial S}{\partial t}=0} \$$
By solving the equation we get the function $S(q,P,t)$, where $P_i=\alpha_i$ are constant. We then find:
\$$ Q_i = \beta_i = \frac{\partial S}{\partial \alpha_i}. \$$
In order to get the solution in the original coordinates, we will use the property:
\$$ p_i = \frac{\partial S}{\partial q_i}. \$$
We thus have the functions:
\$$ \beta_i=\beta_i(\alpha, q, t) \$$
and
\$$ p_i = p_i(\alpha_i, q, t). \$$
From the first equation we can get $q(t)$ and from the second one we have $p(t)$ upon plugging in $q(t)$. $\alpha$ and $\beta$ are constants, which determine initial conditions.

### Example: harmonic oscillator
For a harmonic oscillator with frequency $\omega$ we have:
\$$ \mathcal{H} = \frac{p^2}{2m} + \frac{1}{2}m\omega^2 q^2. \$$
This means that:
\$$ \mathcal{H}\left(q, \frac{\partial S}{\partial q}, t\right)+ \frac{\partial S}{\partial t} =0. \$$
The standard method to solve this is to separate variables:
\$$ S(q, P, t) = W(q, P) + g(t), \$$
which, upon using the fact that $\mathcal{H}$ is independent of $t$, gives:
\$$ \mathcal{H}\left(q, \frac{\partial W}{\partial q}\right) = - \frac{dg}{dt}. \$$
Both sides of the above equation must be constant, as they depend on different variables. We will choose this constant to be $\alpha_1$, which is also equal to the energy of the system (we can choose the new momenta and coordinates arbitrarily):
\$$ \mathcal{H}\left(q, \frac{\partial W}{\partial q}\right) = \alpha_1 = E \$$
and
\$$ \frac{dg}{dt}=-\alpha_1. \$$
Notice the simmilarity of the first equation to the time-independent Schrödinger equation. From the second one we have
\$$ g(t) = -\alpha_1 t \$$
and the first gives
\$$ \frac{1}{2m}\left( \frac{\partial W}{\partial q}\right)^2 + \frac{1}{2}m\omega^2 q^2 = \alpha_1. \$$
We skip the constants that result from integration, as they are arbitrary and can be chosen to be $0$. We will now rearrange:
\$$ \frac{\partial W}{\partial q} = \sqrt{2m\alpha_1 - (m\omega q)^2}. \$$
Let's integrate w.r.t. $q$:
\$$ W(q,\alpha_1) = \int dq \sqrt{2m\alpha_1 - (m\omega q)^2}. \$$
We don't need to calculate this integral. We will now assemble the whole generating function:
\$$ S(q,\alpha_1, t) = -\alpha_1 t + \int dq \sqrt{2m\alpha_1 - (m\omega q)^2}. \$$
As described before, we calculate $\beta_1$:
\$$ \beta_1 = \frac{\partial S}{\partial \alpha_1} = -t + \int dq \frac{\partial}{\partial \alpha_1} \sqrt{2m\alpha_1 - (m\omega q)^2}, \$$
where we pulled the partial derivative inside the integral. This is a standard $\arcsin$ integral:
\$$ \frac{1}{\omega}\int d(m\omega q) \frac{1}{\sqrt{2m\alpha_1 - (m\omega q)^2}} = \frac{1}{\omega} \arcsin \frac{m\omega q}{\sqrt{2m\alpha_1}}. \$$
We thus have
\$$ \boxed{q = \sqrt{ \frac{2E}{m\omega^2}}\sin\left(\omega t+\phi\right)} \$$
where we replaced $\alpha_1$ by $E$ and $\omega\beta_1$ by $\phi$. If we wanted, we can calculate $p$ either the normal way from Hamilton's equations or by using
\$$ p = \frac{\partial S}{\partial q}. \$$
