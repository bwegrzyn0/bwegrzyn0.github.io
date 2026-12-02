---
layout: post
title: "Relativistic aberration of light"
date: 2026-12-02
katex: true
category-displayed: "Special relativity"
category: "special-relativity"
excerpt: "We derive the exact formula for aberration of light directly from the Lorentz transformation. We also derive an approximate formula for the viewing angle change for velocities much smaller than the speed of light."
image: "/assets/images/special-relativity/light-aberration/fig2.svg"
---

### The relativistic velocity transformation 
Consider a frame of reference $K$, which is oriented in such a way that the incoming light ray is in the $xy$ plane (Figure 1a). We consider a second reference frame, $K'$, which is oriented in the same way as $K$ and is moving with velocity $V$ w.r.t. $K$ along the $x,x'$ axis. This configuration means no loss of generality, even though the $x$ axis is fixed to be parallel to $V$. It is because we can always rotate the coordinate system around the $x$ axis so that the light ray lies in the $xy$ plane (Figure 1b).
<p align="center">
<img src="/assets/images/special-relativity/light-aberration/fig1.svg" width="500" />
<img src="/assets/images/special-relativity/light-aberration/fig2.svg" width="500" />
<br>
<em>Fig. 1</em>
</p>


Now consider the [Lorentz transformation]({% post_url 2026-08-19-derivation-of-the-lorentz-transformation%}):
\$$ x'=\Gamma(x-Vt) \$$
\$$ t'=\Gamma\left(t- \frac{V}{c^2}x\right) \$$
\$$ y'=y \$$
\$$ z'=z, \$$
where $\Gamma=\sqrt{1-V^2/c^2}$. We take the total derivative of the first and second equation:
\$$ dx' =\Gamma (dx-Vdt) \$$
\$$ dt' =\Gamma \left(dt - \frac{V}{c^2}dx\right). \$$
As we know the velocity of a body in $K$ is $v_x=dx/dt$ and in $K'$ it is $v_x'=dx'/dt'$. Thus,
\$$ v_x' = \frac{dx-Vdt}{dt- \frac{V}{c^2}dx} = \frac{v_x - V}{1 - \frac{Vv_x}{c^2}}. \$$
For the other axes we have
\$$ v_y' = \frac{dy'}{dt'} = \frac{dy}{\Gamma(dt- \frac{V}{c^2}dx)} = \frac{v_y}{\Gamma(1- \frac{Vv_x}{c^2})} \$$
and by analogy for $z$:
\$$ v_z' = \frac{v_z}{\Gamma(1- \frac{Vv_x}{c^2})}. \$$
This is the **relativistic velocity tranformation**.

### Deriving the angle of aberration
In the configuration described at the beginning of the article, we assumed that the light ray is travelling in the $xy$ plane (which is also the $x'y'$ plane). Because of this, we can say that $z=z'=0$ and thus $v_z=v_z'=0$. Let us now introduce the angle $\theta$ in the $K$ frame, as shown in Figure 2. The speed of light is $c$ (we assume to be in vacuum) and thus
\$$ v_x = c\cos\theta,\, v_y = c\sin\theta. \$$
We introduce an analogous angle $\theta'$ in the $K'$ frame. We now plug this into the relativistic velocity transformation. We will use the equation with $v_x$ and $v_x'$, so:
\$$ c\cos\theta' = \frac{c\cos\theta - V}{1 - \frac{V}{c}\cos\theta}, \$$
so
\$$ \boxed{ \cos\theta' = \frac{\cos\theta - B}{1 - B\cos\theta}} \$$
where $B=V/c$.

<p align="center">
<img src="/assets/images/special-relativity/light-aberration/fig3.svg" width="500" />
<br>
<em>Fig. 2</em>
</p>

We are interested in deriving the formula for $\Delta\theta$ when $V$ is small compared to $c$. In order to do this, we will first calculate $\tan\theta'$ and then $\sin\theta'$. A known identity is:
\$$ 1+\tan^2\theta' = \frac{1}{\cos^2\theta'}. \$$
We rearrange it to get
\$$ \tan^2\theta' = \frac{\left(1-B\cos\theta\right)^2}{(\cos\theta-B)^2}-1= \$$
\$$ = \frac{1-2B\cos\theta+B^2\cos^2\theta-\cos^2\theta+2B\cos\theta-B^2}{\cos^2\theta-2B\cos\theta+B^2} = \$$
\$$ = \frac{\sin^2\theta(1-B^2)}{(\cos\theta-B)^2}. \$$
We then use this to calculate the sine:
\$$ \sin\theta' =\tan\theta'\cos\theta' = \frac{\sin\theta\sqrt{1-B^2}}{\cos\theta-B} \frac{\cos\theta-B}{1-B\cos\theta}. \$$
This simplifies to
\$$ \sin\theta' = \frac{\Gamma \sin\theta}{1-B\cos\theta}. \$$
We will ignore terms of order $B^2$ and more. $\Gamma\approx 1 - \frac{1}{2}B^2$, so we can say $\Gamma\approx 1$ and this gives us
\$$ \sin\theta' \approx \sin\theta\left(1+B\cos\theta\right). \$$
As we know,
\$$ \sin\theta'\approx \sin\theta+\Delta\theta\cos\theta, \$$
so we arrive at the final formula:
\$$ \boxed{\Delta\theta\approx B\sin\theta} \$$
