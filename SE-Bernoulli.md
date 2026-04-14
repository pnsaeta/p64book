# Bernoulli Numbers

Unless Vatche provides a reasonable justification, I suspect I'll omit this section!

The Bernoulli numbers $B_n$ arise in many computational physics problems; they may be defined by
\begin{equation*}
    \frac{t}{e^t-1} = \sum_{n=0}^\infty \frac{B_n t^n}{n!}
\end{equation*}
One way to work out the first few Bernoulli numbers is to multiply both sides by $(e^t-1)/t$ to get
\begin{align*}
  1 &= t^{-1} \left(e^t - 1\right) \left(B_0 + B_1 t + \frac{B_2 t^2}{2!} + \cdots\right)  \\
  1 &= \left(1 + \frac{t}{2!} + \frac{t^2}{3!} + \cdots\right)\left(B_0 + B_1 t + \frac{B_2 t^2}{2!} + \cdots\right) 
\end{align*}
The only term on the right that has $t^0$ in it is $B_0$, so we deduce that $B_0 = 1$.
There are two terms that involve $t^1$, which gives
\begin{equation*}
    0 = B_0 \frac{t}{2} + B_1 t = \left(\frac{B_0}{2} + B_1\right)t
    \longrightarrow B_1 = -\frac12
\end{equation*}
Gathering terms proportional to $t^2$ yields
\begin{equation*}
    0 = \left(\frac{B_0 }{3!} + \frac{B_1}{2!} + \frac{B_2}{2!} \right)t^2
    = \left( \frac16 - \frac14 + \frac{B_2}{2}\right)t^2 \longrightarrow B_2 = \frac16
\end{equation*}

A routine to compute the first $n$ Bernoulli numbers is available in `scipy.special.bernoulli`:

~~~~ python
from scipy.special import bernoulli

bernoulli(6)
array([ 1.        , -0.5       ,  0.16666667,  0.        , -0.03333333,
        0.        ,  0.02380952])
~~~~

As you can probably guess from this output, the Bernoulli numbers for odd $n \ge 3$ all vanish.
