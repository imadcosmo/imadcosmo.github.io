---
title: 'Why is $a = (1+z)^{-1}$?'
plain_title: "Why is a equals to 1 over 1+z?"
date: 2026-12-10
tags: ["cosmology", "derivation", "[why]"]
---
**Alternative Title** : Relation between scale factor and redshift

**Series** : [Why is it like that?](https://imadcosmo.github.io/posts/why-is-it-like-that/)

**p.s.** Most of the derivation here is actually to \"proof\" the relation
$\frac{\lambda_o}{\lambda_e}=\frac{a_o}{a_e}$, or in other words,
$a \propto \lambda$. If you're already satisfied with that (e.g. think
that it made sense) you can jump to equation (3) here.

We start the discussion by looking at the Robertson-Walker metric,
$$ds^2 = -c^2 \, dt^2 + a(t)^2 [dr^2 + S_k(r) \, d\Omega^2].$$ Now we
consider the path taken by light, what's called the *null geodesic*. For
this path we apply $ds^2 = d\Omega^2 = 0$. You could think zero $ds^2$
means that photons, as a massless object, has given up its motion fully
to the space geometry which is the right-hand side of the equation
above. Meanwhile zero $d\Omega^2$ means that light rays travel in a
straight path. What's left from the metric is : $$\begin{align*}
    0 &= -c^2 \, dt^2 + a(t)^2 \, dr^2 \\
    c^2 \, dt^2 &= a(t)^2 dr^2 \,.
\end{align*}$$ We can take the square root of both sides,
$$\begin{align*}
    c \, dt &= a(t) \, dr \\
    c \frac{dt}{a(t)} &= dr  \,,
\end{align*}$$ and integrate it following the lights' path: since it is
being emitted $(t_e)$ until it is being observed $(t_0)$, and going from
distance 0 to r, $$\begin{align*}
    c\int_{t_e}^{t_o}\frac{dt}{a(t)} &= \int_0^r dr \\   
    c\int_{t_e}^{t_o}\frac{dt}{a(t)} &= r \,.\tag{1}
\end{align*}$$

The next step is to imagine our light as a transversal wave, with
oscillating nature between peaks and valleys. Equation (1) tells us the
distance $r$ traveled by a point in that wave. We can think that there
is another point in the wave, one wavelength away. As the light-wave
propagates, there is a time interval between the two wave points,
$t = \lambda / c$. Adding this to integral boundaries in equation (1),
we now get the expression for distance traveled by our second point :
$$\begin{align*}
    c\int_{t_e + \frac{\lambda_e}{c}}^{t_o + \frac{\lambda_o}{c}}\frac{dt}{a(t)} &= \int_0^r dr \nonumber\\
    c\int_{t_e + \frac{\lambda_e}{c}}^{t_o + \frac{\lambda_o}{c}}\frac{dt}{a(t)} &= r \,.\tag{2}
\end{align*}$$ Notice that we have distinguish the wavelength of light
when it is emitted $(\lambda_e)$ and when it gets observed
$(\lambda _o)$.

Equation (1) and (2) are equally describing $r$, so we can write
$$c\int_{t_e}^{t_0}\frac{dt}{a(t)} = c\int_{t_e + \frac{\lambda_e}{c}}^{t_0 + \frac{\lambda_0}{c}}\frac{dt}{a(t)}\,.$$
Eliminating c and subtracting both sides by
$\int_{t_e+\frac{\lambda_e}{c}}^{t_0} \frac{dt}{a(t)}$, this becomes
$$\begin{align*}
    \int_{t_e}^{t_0}\frac{dt}{a(t)} - \int_{t_e+\frac{\lambda_e}{c}}^{t_0} \frac{dt}{a(t)} &= \int_{t_e + \frac{\lambda_e}{c}}^{t_0 + \frac{\lambda_0}{c}}\frac{dt}{a(t)} - \int_{t_e+\frac{\lambda_e}{c}}^{t_0} \frac{dt}{a(t)} \\
    \int_{t_e}^{t_0}\frac{dt}{a(t)} + \int_{t_0}^{t_e+\frac{\lambda_e}{c}} \frac{dt}{a(t)} &= -\int_{t_0 + \frac{\lambda_0}{c}}^{t_e + \frac{\lambda_e}{c}}\frac{dt}{a(t)} - \int_{t_e+\frac{\lambda_e}{c}}^{t_0} \frac{dt}{a(t)}\,,
\end{align*}$$ where in the second line we simply switched integral
boundaries with the cost of switching the signs too. By recalling the
following integral property,
$$\int_a^cf(x) \, dx = \int_a^b f(x) \, dx + \int_b^c f(x) \, dx\,,$$
our equation can be shortened to be $$\begin{align*}
  \int_{t_e}^{t_e + \frac{\lambda_e}{c}} \frac{dt}{a(t)} &= -\int_{t_0 + \frac{\lambda_0}{c}}^{t_0} \frac{dt}{a(t)} \\
  \int_{t_e}^{t_e + \frac{\lambda_e}{c}} \frac{dt}{a(t)} &= \int_{t_0}^{t_0 + \frac{\lambda_0}{c}} \frac{dt}{a(t)} \,.
\end{align*}$$

Even though $a$ is a function of $t$, we can see that our integral
boundaries are very short time intervals (only a single wavelength
apart). In this brief time spans, the size of the universe doesn't
change significantly. In other word, $a$ can be thought to be constant
and pulled out of the integrals,
$$\frac{1}{a(t_e)} \int_{t_e}^{t_e + \frac{\lambda_e}{c}} dt = \frac{1}{a(t_0)} \int_{t_0}^{t_0 + \frac{\lambda_0}{c}} dt\,.$$
At this point we have made a difference between the universes' scale
factor today and when the light is emitted. For the rest, we can
evaluate the integral and found $$\begin{align*}
    \frac{1}{a(t_e)} \left[\left(t_e + \frac{\lambda_e}{c}\right) - t_e\right] &= \frac{1}{a(t_0)} \left[\left(t_0 + \frac{\lambda_0}{c} \right) - t_0\right] \\ 
    \frac{1}{a(t_e)} \frac{\lambda_e}{c} &= \frac{1}{a(t_0)} \frac{\lambda_0}{c} \\
    \frac{\lambda_e}{a(t_e)} &= \frac{\lambda_0}{a(t_0)} \\
    \frac{\lambda_0}{\lambda_e} &= \frac{a(t_0)}{a(t_e)}\,. \tag{3}
\end{align*}$$ The main job is done. Now we relate this to the
definition of redshift,
$$z = \frac{\Delta \lambda}{\lambda_e} = \frac{\lambda_0 - \lambda_e}{\lambda_e} = \frac{\lambda_0}{\lambda_e} - 1$$
$$\begin{equation}
    1 + z = \frac{\lambda_0}{\lambda_e}\,. \tag{4}
\end{equation}$$ By realizing the equivalence of equation (4) and (3),
we get $$1 + z = \frac{a(t_0)}{a(t_e)}$$ $$1 + z = \frac{1}{a(t_e)}$$
and for general $t$, $$\boxed{a(t) = \frac{1}{1+z}}$$
