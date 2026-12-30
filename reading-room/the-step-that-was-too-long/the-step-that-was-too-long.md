# The step that was too long

A computer solves an equation of motion by walking: it looks which way things are going, takes a step in that direction, and looks again. Shorter steps mean more work. So why not take long ones? This lesson lets you find out what happens then, and it is not what most people expect.

## The simplest walk

Something decays, and the more there is of it, the faster:

$$
\dot{y} = -\lambda y, \quad y(0) = 1
$$

Let the rate be $\lambda = 1.5$ {0.5..4} and the step $h = 0.3$ {0.05..2}. Euler's rule goes on for one step in the direction that holds at its beginning, and that makes a sequence:

$$
u_{n+1} = u_n - h \lambda u_n, \quad u_0 = 1
$$

::: figure {x=0..10 y=-1.6..1.6}
$e^{-\lambda x}$ {quiet}
$(n h, u_n), 0 \le n \le 40$ {red joined}
The true decay, and the walk with steps of the length h.
:::

::: question Predict before you pull: what happens to the walk when the step becomes longer and longer?

- [ ] It only becomes less exact.
- [ ] It decays too fast, but it always decays.
- [x] At some length it stops decaying, and beyond that it grows.

::: hint

Write one step as a multiplication: $u_{n+1} = (1 - h \lambda) u_n$. What if the factor is $-1$?

::: right

Now find out where, and why just there.

::: wrong

Pull $h$ up to $2$, slowly.

:::

With the present step, each step multiplies by $F = 1 - h \lambda$, now $F =$.

::: when $h \lambda < 1$

The factor lies between $0$ and $1$. The walk decays as it should, only a little too fast.

::: or when $h \lambda = 1$

The factor is $0$. One single step leads to nothing at all, and there the walk stays.

::: or when $h \lambda < 2$

The factor is negative. The walk jumps over zero with every step, and yet it becomes smaller. A decay that changes its sign is nonsense, but one that heals.

::: or when $h \lambda = 2$

The factor is $-1$. The walk jumps to and fro for ever.

::: otherwise

The factor is below $-1$. Every step makes the error larger than it was. The equation describes something that vanishes, and the computer reports an explosion.

:::

::: question Set the numbers so that the walk changes its sign with each step and still dies out.

::: goal $1 < h \lambda < 2$

::: right

And now $\lambda$ alone: with a faster decay the same step may be too long. The slowest process decides how long one has to compute, and the fastest one how short the steps must be. Equations with both are called stiff.

:::

::: question How long may the step be at the most, if the walk is not to grow?

::: answer $h = \frac{2}{\lambda}$

::: hint

The factor $1 - h \lambda$ must not lie below $-1$.

::: unsure

Give a formula with $\lambda$, or the number for the present $\lambda$.

::: right

For the present rate this is $\frac{2}{\lambda} =$.

:::

## Looking at the other end

::: explain A rule that cannot explode

::: step Euler's rule

The slope is taken where the step begins:

$$
\frac{u_{n+1} - u_n}{h} = -\lambda u_n
$$

::: step Take it where the step ends

$$
\frac{v_{n+1} - v_n}{h} = -\lambda v_{n+1}
$$

The unknown stands on both sides now. For this equation that does no harm.

::: step Solve for it

$$
v_{n+1} = \frac{v_n}{1 + h \lambda}
$$

::: step Look at the factor $h \to 2$ {3s}

The factor $\frac{1}{1 + h \lambda} =$ lies between $0$ and $1$ for every step, however long. This rule can be inexact, but it cannot explode.

:::

$$
v_{n+1} = \frac{v_n}{1 + h \lambda}, \quad v_0 = 1
$$

::: figure {x=0..10 y=-1.6..1.6}
$e^{-\lambda x}$ {quiet}
$(n h, u_n), 0 \le n \le 40$ {red joined}
$(n h, v_n), 0 \le n \le 40$ {blue joined}
Red looks at the beginning of each step, blue at its end.
:::

## Stable is not the same as exact

That a walk does not explode says nothing about where it arrives. Compare the values after the time $1$, for $N$ steps of the length $\frac{1}{N}$. The truth is $e^{-\lambda} =$.

| $N$ | $a = \lvert (1 - \frac{\lambda}{N})^N - e^{-\lambda} \rvert$ | $b = \lvert (1 + \frac{\lambda}{N})^{-N} - e^{-\lambda} \rvert$ | $c = \lvert (1 - \frac{\lambda}{N} + \frac{\lambda^2}{2 N^2})^N - e^{-\lambda} \rvert$ |
| ---: | ---: | ---: | ---: |
| 2 |  |  |  |
| 4 |  |  |  |
| 8 |  |  |  |
| 16 |  |  |  |
| 32 |  |  |  |
| 64 |  |  |  |

The third column belongs to a rule that looks twice in every step, once at its beginning and once where Euler's rule would end.

::: figure {x=1.5..80 y=1e-6..1 logx logy grid}
$(N, a)$ {red joined "beginning"}
$(N, b)$ {blue joined "end"}
$(N, c)$ {green joined "both"}
The error against the number of steps. Both scales go in powers.
:::

::: question How much smaller does the error of the green rule become when the number of steps is doubled?

::: answer $4$ {±15%}

::: hint

Divide two neighboring numbers in the last column, far down in the table.

::: right

Halving the step divides the error by four: the rule is of the second order. The other two gain only a factor of two.

::: wrong

Take the last two rows. Further up the rule has not found its pace yet.

:::

That is what the table shows for one equation. That it holds for every smooth one is proved by comparing Taylor series, and not by a longer table.

::: more What the slopes in the figure mean

If the error is $C N^{-p}$, then its logarithm is $\ln C - p \ln N$: a straight line with the slope $-p$. Red and blue fall by one decade for each decade of steps, green by two.

:::
