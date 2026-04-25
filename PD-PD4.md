# Combining Fourier Transforms and PDEs

We showed in [the introduction to partial differential equations](./PD-PD1.md) that the equation governing the temperature $u(x,t)$ in a uniform insulated rod subject to a source function $g(x,t)$ is
\begin{equation}
  c \rho u_t - \kappa u_{xx} = g(x,t)
\end{equation}
which is called the **diffusion equation**. We expect that as time passes, temperature variations will be smoothed out as heat flows from hot regions to cold regions.

For an arbitrary source term $g(x,t)$, this is a challenging equation to solve. However, we can make useful progress by imagining that the source (forcing) function $g(x,t)$ is a superposition of unit impulses delivered at position $x = x'$ and time $t = t'$. That is, we seek to solve for the function $G(x,t)$ such that
\begin{equation}\label{eq:Green}
  c \rho G_t(x,t) - \kappa G_{xx}(x,t) = \delta(x-x') \delta(t-t')
\end{equation}
Once we find a solution to [Eq. (%s)](#eq:Green), we can combine all these impulses by integrating, since the (arbitrary) forcing function $g(x,t)$ can be represented as
\begin{equation*}
    g(x,t) = \int_{-\infty}^\infty \dd{x'} \int_{-\infty}^\infty \dd{t'} g(x', t') \delta(x-x') \delta(t-t')
\end{equation*}
The function $G(x,t)$ that describes how the system responds to a unit impulse (i.e., solves [Eq. (%s)](#eq:Green)) is called a **Green's function**.

## Approach: Fourier transforms

To solve [Eq. (%s)](#eq:Green), note that the delta functions scream that we integrate over them, since that is their mission in life. Therefore, let us take the (double) Fourier transform of the equation, to obtain the equation for $\tilde{G}(k,\omega)$:
\begin{align*}
  \int_{-\infty}^{\infty} \dd{t} e^{i\omega t} \int_{-\infty}^{\infty} \dd{x} e^{i k x} &\left(c \rho \pdv{G}{t} - \kappa \pdvs{G}{x}\right) \\
  &=
  \int_{-\infty}^{\infty} \dd{t} e^{i\omega t} \int_{-\infty}^{\infty} \dd{x} e^{i k x} \delta(x-x') \delta(t-t')
   \\
  \left[c \rho (-i\omega) - \kappa (-i k)^2\right] \tilde{G} &= e^{i(kx'+\omega t')}  \\
  \tilde{G}(k,\omega) &= \frac{e^{i(kx'+\omega t')}}{\kappa k^2 - i c \rho \omega}
\end{align*}
To evaluate the integrals on the left-hand side, I have integrated by parts and assumed that $G$ dies strongly enough at infinity.

Now, "all" that remains is for us to take the (double) inverse Fourier transform to obtain the function $G(x,t)$. Piece of cake!? That is, the integral we need to compute is
\begin{equation}
  G(x,t) = \frac{1}{2\pi} \int_{-\infty}^{\infty} \dd{k}\frac{1}{2\pi} \int_{-\infty}^\infty \dd{\omega}
  \frac{e^{i(kx'+\omega t')}}{\kappa k^2 - i c \rho \omega}
  e^{-i\omega t} e^{-ikx}
\end{equation}

A quick peek at the denominator, which is linear in $\omega$, suggests that we should integrate first with respect to $\omega$. Rearranging to integrate first over $\omega$
\begin{equation*}
    G(x,t) = \frac{1}{2\pi} \int_{-\infty}^{\infty} \dd{k} e^{-ik (x-x')} 
    \frac{1}{-2\pi i c \rho} \int_{-\infty}^\infty \dd{\omega} \frac{e^{-i\omega(t-t')}}
    {\omega + i \kappa k^2/c\rho}
\end{equation*}
we note that the pole lies on the negative imaginary axis, as illustrated in [Figure %s](#pd4-uhp-omega). Consider first the case that $t < t'$. Along a semicircular arc in the upper half-plane, the numerator goes strongly to zero and contributes nothing to a contour integral that includes the real axis. Since this contour contains no poles, the value of the integral is zero. That's reassuring! Before the source is applied at $t = t'$ it contributes nothing to $G(x,t)$.

:::{figure} figs/UHP-omega.webp
:width: 350px
:label: pd4-uhp-omega

When $t - t' < 0$, we can close the contour in the upper half-plane without modifying the value of the integral along the real axis.
:::

For $t > t'$, we must close in the lower half-plane to drive the contribution of the exponential along the semicircular arc to zero, which means that our contour now contains the pole. Noting that we now traverse the contour in the negative direction, the residue theorem allows us to evaluate the integral to get
\begin{align*}
  G(x,t) &= \frac{1}{2\pi} \int_{-\infty}^{\infty} \dd{k} e^{-ik (x-x')} 
    \frac{1}{-2\pi i c \rho}
    (-2\pi i) e^{-i(t-t')(-i\kappa k^2/c\rho)}   \\
    &= \frac{1}{2\pi} \int_{-\infty}^{\infty} \dd{k} e^{-ik (x-x')} 
    \frac{1}{c\rho} e^{-\kappa k^2 (t-t') / c\rho}  \\
    &= \frac{1}{2\pi c \rho} \int_{-\infty}^{\infty} \dd{k}
    \exp\left[
      -\underbrace{\frac{\kappa (t-t')}{c\rho}}_{\alpha} k^2 - \underbrace{i(x-x')}_{\beta} k
      \right]
\end{align*}
What remains is a Gaussian integral, which we know how to do. We get
\begin{align*}
  G(x,t) &= \frac{1}{2\pi c\rho} \sqrt{\frac{\pi c \rho}{\kappa(t-t')}} e^{-c\rho (x-x')^2 / 4\kappa(t-t')}   \\
  G(x,t) &= \begin{cases}
    0 & t < t' \\
    \frac{1}{c\rho} \sqrt{\frac{D}{4\pi(t-t')}} \exp\left[-\frac{D(x-x')^2}{4(t-t')}\right] & t > t'
  \end{cases}
\end{align*}
where the thermal diffusivity is $D = c\rho / \kappa$ and in the last line I have included the prior result for times before $t'$.

Does this result make sense? As $t \to t'$, $G(x,t)$ becomes a Gaussian spike centered at $x'$ with area $1/c\rho$. As time passes, the spike spreads out. The width (standard deviation) of the temperature spike is
\begin{equation*}
    \sigma(t-t') = \sqrt{\frac{2(t-t')}{D}}
\end{equation*}
which grows in time proportional to $\sqrt{t-t'}$. Indeed, that's just how heat spreads out (diffuses).
