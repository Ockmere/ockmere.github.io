# Three ways to come to rest

Pull a mass on a spring aside and let it go. In honey it creeps back. In air it swings for a long time. Somewhere between them lies the brake that brings it home the fastest, and this page is about finding it.

The spring alone would let the mass swing with the frequency $\omega_0 = 2$ {0.5..4}. The brake is as strong as $\gamma = 0.25$ {0..5}. It is now $t = 0$ {0..12 12s} seconds after the mass was let go at $x = 1$.

::: figure {x=-1.6..1.6 y=-0.5..0.5 plain}
$P = (x(t), 0)$ {red}
$\operatorname{spring}((-1.6, 0), P)$
$\overline{(0, -0.3) (0, 0.3)}$ {quiet dashed}
The mass on its spring. The dashed line is where it rests.
:::

::: figure {x=0..12 y=-1.1..1.1}
$x(t), 0 \le t \le 12$ {red}
$(t, x(t))$ {red}
$e^{-\gamma t}, 0 \le t \le 12$ {quiet dashed ""}
Its displacement against time.
:::

With this brake the mass [swings through its rest and comes back](ockmere:when 0 < \gamma < \omega_0)[returns as fast as it can without swinging](ockmere:when \gamma = \omega_0)[never stops swinging](ockmere:when \gamma = 0)[creeps back and never swings](ockmere:otherwise). Try [air](ockmere:\gamma=0.1), [oil](ockmere:\gamma=\omega_0) and [honey](ockmere:\gamma=2.2\omega_0), or lay one beside another: here is [oil](ockmere:beside \gamma=\omega_0) and here is [honey](ockmere:beside \gamma=2.2\omega_0), drawn faintly behind what you have now.

## Where the three ways come from

::: explain From the forces to a square root

Everything follows from one equation. The spring pulls back in proportion to the displacement, and the brake pulls against the velocity.

::: step What the forces say

$$
\ddot{x} = -2 \gamma \dot{x} - \omega_0^2 x, \quad x(0) = 1, \quad \dot{x}(0) = 0
$$

The first term is [the brake](ockmere:see \gamma), the second is [the spring](ockmere:see \omega_0).

::: step Try something that keeps its shape

A derivative of $e^{\lambda t}$ is the same thing again, multiplied by $\lambda$. Put it in, and what remains is not a differential equation any more:

$$
\lambda^2 e^{\lambda t} + 2 \gamma \lambda e^{\lambda t} + \omega_0^2 e^{\lambda t} = 0
$$

::: step Divide by what is never zero

$$
\lambda^2 + 2 \gamma \lambda + \omega_0^2 = 0
$$

::: step Solve the quadratic

$$
\lambda = -\gamma \pm \sqrt{\gamma^2 - \omega_0^2}
$$

The whole story is in the sign beneath the root. Now it is $\gamma^2 - \omega_0^2 =$.

::: step A weak brake $\gamma \to 0.3 \omega_0$ {2s}

The root is imaginary. An imaginary exponent is a rotation, so the mass swings, and $-\gamma$ makes the swings smaller.

::: step The border $\gamma \to \omega_0$ {2s}

The root vanishes. Both solutions become one, and a second one has to be found: it is $t e^{-\gamma t}$.

::: step A strong brake $\gamma \to 2 \omega_0$ {2s}

The root is real. There are two ways of dying out, a fast one and a slow one, and in the end only the slow one is left.

:::

## The solution

::: when $\gamma < \omega_0$

The mass swings with $\Omega = \sqrt{\omega_0^2 - \gamma^2}$, which is a little less than $\omega_0$:

$$
x = e^{-\gamma t} \left( \cos \Omega t + \frac{\gamma}{\Omega} \sin \Omega t \right)
$$

One swing takes $\frac{2 \pi}{\Omega} =$ seconds, and after it only the part $e^{-2 \pi \gamma / \Omega} =$ of the displacement is left.

::: or when $\gamma = \omega_0$

This is the border between swinging and creeping:

$$
x = (1 + \gamma t) e^{-\gamma t}
$$

::: otherwise

There are two rates, $r = \gamma + \sqrt{\gamma^2 - \omega_0^2}$ and $s = \gamma - \sqrt{\gamma^2 - \omega_0^2}$, the one fast and the other slow:

$$
x = \frac{r e^{-s t} - s e^{-r t}}{r - s}
$$

More brake makes $s$ smaller: the slow way of dying out becomes slower still, and in the end it is the only one that is left.

:::

These formulas were derived. The curve above was not drawn from them: it was computed from the equation of motion alone, step by step. That the two agree is a check of both, and not the proof of either.

## The same motion, seen without time

Put the displacement to the right and the velocity upwards. One point then says everything about the present, and the equation says where it goes from there.

::: figure {x=-1.3..1.3 y=-2.6..2.6}
$(x(t), \dot{x}(t)), 0 \le t \le 12$ {blue}
$(x(t), \dot{x}(t))$ {red}
Displacement and velocity. Rest is the point in the middle.
:::

[A spiral means that the mass swings: each turn is one swing.](ockmere:when \gamma < \omega_0)[No turn is completed: the point goes to the middle along one side.](ockmere:otherwise)

## Which brake is the best?

::: question Before you try it: which brake brings the mass to rest the soonest, so that it stays within $0.05$ of its place?

- [ ] The strongest one.
- [ ] Exactly $\gamma = \omega_0$, the one that just does not swing.
- [x] One that is a little weaker than $\omega_0$.

::: hint

A strong brake holds back the mass on its way home as well.

::: hint

Must the mass never pass its place, or must it only stay close to it?

::: right

Once it may pass its place by a twentieth, it can come faster. The table shows by how much.

::: wrong

Go through the rows of the table, and look at the last column.

:::

Each row is computed with its own brake. Click the first cell to see that motion in the figures above.

| Brake | Its strength | After two seconds | After four seconds |
| --- | ---: | ---: | ---: |
| [air](ockmere:\gamma=0.05\omega_0) | $\gamma / \omega_0 =$ | $x(2) =$ | $x(4) =$ |
| [a door closer](ockmere:\gamma=0.7\omega_0) | $\gamma / \omega_0 =$ | $x(2) =$ | $x(4) =$ |
| [the border](ockmere:\gamma=\omega_0) | $\gamma / \omega_0 =$ | $x(2) =$ | $x(4) =$ |
| [honey](ockmere:\gamma=2.2\omega_0) | $\gamma / \omega_0 =$ | $x(2) =$ | $x(4) =$ |

::: question Now find it. Pull $\gamma$ until the mass passes its place by at most a twentieth and yet swings.

::: goal $0.69 \omega_0 < \gamma < \omega_0$

::: hint

How far the mass goes beyond its place depends on $\gamma / \omega_0$ alone. Begin at the border and make the brake weaker.

::: right

The first swing beyond the place is as large as $e^{-\pi \gamma / \Omega}$. That is a twentieth when $\gamma \approx 0.69 \omega_0$. Door closers and measuring instruments are built near this number.

:::

::: more Where the twentieth comes from

At the end of the first half swing, $\Omega t = \pi$, the sine vanishes and the cosine is $-1$. So the mass stands at $-e^{-\pi \gamma / \Omega}$. This is $-\frac{1}{20}$ when $\frac{\pi \gamma}{\Omega} = \ln 20$, and with $\Omega^2 = \omega_0^2 - \gamma^2$ that gives

$$
\frac{\gamma}{\omega_0} = \frac{\ln 20}{\sqrt{\pi^2 + (\ln 20)^2}}
$$

In numbers it is $\frac{\ln 20}{\sqrt{\pi^2 + (\ln 20)^2}} =$.

:::
