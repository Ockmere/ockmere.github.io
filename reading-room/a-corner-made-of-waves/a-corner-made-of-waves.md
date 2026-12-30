# A corner made of waves

A sine has no corners and no jumps. Can enough of them make a function that jumps? Fourier said yes. His colleagues did not believe him, and they had a point: something remains at the jump that no number of waves removes.

## Adding waves

Take $n = 1$ {1..40} waves, with the frequencies $1, 3, 5, \dots$ and each as much weaker as it is faster:

$$
S(u) = \frac{4}{\pi} \sum_{k=1}^{n} \frac{\sin((2 k - 1) u)}{2 k - 1}
$$

::: figure {x=-3.5..3.5 y=-1.5..1.5 pi}
$\operatorname{sgn}(\sin x)$ {quiet}
$y = S(x)$ {red}
The sum of the waves, and the function that jumps.
:::

::: explain One wave after another

::: step One wave $n \to 1$ {1s}

It is as high as $\frac{4}{\pi} =$, and has little in common with a jump.

::: step Two waves $n \to 2$ {1s}

The second presses the hill down in the middle and lifts its sides.

::: step Five waves $n \to 5$ {2s}

The top becomes flat, and the sides become steep.

::: step Forty waves $n \to 40$ {4s}

Almost everywhere the sum now lies on the function. Look at the jump.

:::

## Where the numbers come from

::: ways Why $\frac{4}{\pi}$, and why only odd waves?

::: way By asking each wave for its share

Suppose that the function is a sum of waves, $f(u) = \sum_m b_m \sin m u$. Multiply by one of them and integrate over a half turn. Different waves cancel, $\int_0^\pi \sin m u \, \sin j u \, du = 0$, and of the wave itself $\frac{\pi}{2}$ is left:

$$
b_m = \frac{2}{\pi} \int_0^\pi f(u) \sin m u \, du
$$

There $f(u) = 1$, and the integral can be done:

$$
b_m = \frac{2}{\pi} \cdot \frac{1 - \cos m \pi}{m}
$$

For an even $m$ the cosine is $1$ and nothing is left. For an odd one it is $-1$, and $b_m = \frac{4}{\pi m}$.

::: way By the smallest error

Ask instead for the number $b$ that makes one wave fit best, so that the mean square of $1 - b \sin u$ is as small as possible. For the first wave:

$$
E(b) = \frac{1}{\pi} \int_0^\pi (1 - b \sin s)^2 \, ds
$$

::: figure {b=0..2.5 y=0..1.1}
$E(b)$ {blue}
How far one wave is from the function, for each height of the wave.
:::

The lowest place is $\operatorname{argmin}_{0 \le b \le 2} E(b) =$, and $\frac{4}{\pi} =$. The number was found here by searching, and in the other way by a derivation. They answer different questions, and it is a theorem that the answers agree.

:::

## What remains at the jump

::: question Before you look: with more and more waves, what becomes of the peak beside the jump?

- [ ] It becomes lower and vanishes.
- [x] It moves toward the jump and stays equally high.
- [ ] It grows without bound.

::: hint

Go from $5$ to $40$ waves and watch the height of the peak, not its place.

::: right

This surprised people as late as 1899, when Gibbs explained it. The peak stays, and it becomes narrower without end.

::: wrong

The table measures the peak.

:::

The first peak stands at $u = \frac{\pi}{2 n}$. Each row has its own number of waves:

| $n$ | Place $\frac{\pi}{2 n}$ | Height $S(\frac{\pi}{2 n})$ | $S(1)$ |
| ---: | ---: | ---: | ---: |
| 1 |  |  |  |
| 2 |  |  |  |
| 5 |  |  |  |
| 10 |  |  |  |
| 20 |  |  |  |
| 40 |  |  |  |

The place goes to the jump. The height goes to a number that is not $1$. At a fixed place, as $u = 1$, the sum does go to $1$.

::: explain How high the peak stays

::: step Put the place into the sum

$$
S\left(\frac{\pi}{2 n}\right) = \frac{4}{\pi} \sum_{k=1}^{n} \frac{1}{2 k - 1} \sin \frac{(2 k - 1) \pi}{2 n}
$$

::: step Name the places between $0$ and $\pi$

With $v_k = \frac{(2 k - 1) \pi}{2 n}$, which are $\frac{\pi}{n}$ apart, it is

$$
S\left(\frac{\pi}{2 n}\right) = \frac{2}{\pi} \sum_{k=1}^{n} \frac{\sin v_k}{v_k} \cdot \frac{\pi}{n}
$$

::: step See the strips

These are $n$ strips beneath $\frac{\sin v}{v}$, each measured in its middle. With more waves the strips become finer, and the sum becomes the area:

$$
\lim_{n \to \infty} S\left(\frac{\pi}{2 n}\right) = \frac{2}{\pi} \int_0^\pi \frac{\sin v}{v} \, dv
$$

:::

The area is $\frac{2}{\pi} \int_0^\pi \frac{\sin v}{v} \, dv =$. The function jumps by $2$, and the sum goes too far by about nine hundredths of that, for ever.

::: figure {v=0..3.1416 y=0..1.1 pi}
$g(v) = \frac{\sin v}{v}$ {blue}
$\operatorname{midsum}(g, 0, \pi, n)$ {red}
The strips that are the peak. There are as many as there are waves.
:::

## No contradiction

::: when $n \ge 20$

At every single place except the jump, the sum comes as close to the function as one likes. The number of waves that this takes is larger the nearer the place is to the jump, and no number is enough for all places at once. This is the difference between convergence at each point and uniform convergence, and at a jump there is only the first.

::: otherwise

Take [forty waves](ockmere:n=40), and look once more at the peak. What you see leads to a distinction that mathematicians needed most of a century for.

:::

::: more A function without a jump

If the function has only a corner, the waves become weaker as $\frac{1}{m^2}$, and the sum of all of them beyond the first $n$ goes to zero. Then nothing remains at the corner:

::: figure {x=-3.5..3.5 y=-0.2..1.2 pi}
$\frac{\arccos(\cos x)}{\pi}$ {quiet}
$y = \frac{1}{2} - \frac{4}{\pi^2} \sum_{k=1}^{n} \frac{\cos((2 k - 1) x)}{(2 k - 1)^2}$ {red}
A roof made of the same number of waves.
:::

:::
