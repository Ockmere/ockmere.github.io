# A slope that must occur

You drive a hundred kilometers in one hour. Then at some moment your speedometer showed exactly a hundred. This is a theorem, and like every theorem it has assumptions. Here you can take them away one by one and see it fall.

## The claim

::: figure {x=-0.5..4.5 y=-0.5..8}
$f(x) = \frac{1}{4} x^3 - x^2 + \frac{3}{2} x + 1$ {red}
$A = (0.3, f(0.3))$ {blue fixed}
$B = (4, f(4))$ {blue fixed}
$\overleftrightarrow{A B}$ {blue thin}
$\operatorname{tangent}(f, c)$ {green}
A curve, the line through two of its points, and a tangent that you can move.
:::

The tangent touches the curve at $c = 1$ {0..4}. There the slope is $f'(c) =$, and the line has the slope $S = \frac{f(4) - f(0.3)}{4 - 0.3}$, that is $S =$.

::: question Pull $c$ until the tangent is parallel to the line.

::: goal $|f'(c) - S| < 0.05$

::: hint

Where the curve is flat the tangent is too flat. Go to the right.

::: right

There is such a place, and the theorem says that there always is. [Here it is](ockmere:c=2.68). A search between the ends, $f'(z) = S, z \approx 2.5$, gives $z =$.

:::

**The mean value theorem.** If $f$ is continuous from $a$ to $b$, ends included, and has a derivative everywhere between them, then between them there is a place $c$ with

$$
f'(c) = \frac{f(b) - f(a)}{b - a}
$$

## The proof

::: explain Tilt the curve until the line is level {one}

The idea is to turn the claim into one that can be seen at once.

::: step Subtract the line

Look at the distance between the curve and the line, measured upwards:

$$
D(x) = f(x) - f(a) - \frac{f(b) - f(a)}{b - a} (x - a)
$$

::: step It begins and ends with nothing

$$
D(a) = f(a) - f(a) - 0 = 0
$$

$$
D(b) = f(b) - f(a) - \left( f(b) - f(a) \right) = 0
$$

::: step It has a highest and a lowest place

This is where *continuous, ends included* is used: a continuous function takes a largest and a smallest value there. If both lie at the ends, then $D$ is zero everywhere, and any place will do. Otherwise one of them lies *between* the ends. Call it $c$.

::: step At such a place the derivative is zero

This is where *has a derivative everywhere between* is used. If $D'(c)$ were positive, $D$ would be larger just to the right and smaller just to the left of $c$, so $c$ would be neither the highest place nor the lowest. The same holds if it were negative. So

$$
D'(c) = 0
$$

::: step Undo the subtraction

$$
D'(c) = f'(c) - \frac{f(b) - f(a)}{b - a} = 0
$$

And this is the claim. The proof says *that* there is a place. It does not say where, nor how many there are.

:::

## Take the assumptions away

::: ways Three functions from $-1$ to $1$

::: way Everything holds

::: figure {x=-1.5..1.5 y=-0.5..2.5}
$p(x) = \frac{1}{2} x^2 + \frac{1}{2} x + 1$ {red}
$P = (-1, p(-1))$ {blue fixed}
$Q = (1, p(1))$ {blue fixed}
$\overline{P Q}$ {blue thin}
$\operatorname{tangent}(p, 0)$ {green}
A smooth curve. The slope of the line occurs at $0$.
:::

For a parabola the place always lies just in the middle. For other curves it does not.

::: way A corner

::: figure {x=-1.5..1.5 y=-0.5..2.5}
$|x|, -1 \le x \le 1$ {red}
$P = (-1, 1)$ {blue fixed}
$Q = (1, 1)$ {blue fixed}
$\overline{P Q}$ {blue thin}
Continuous, but without a derivative at 0.
:::

The line is level, so the slope $0$ would have to occur. But on the left of the corner every slope is $-1$, and on the right every slope is $1$. *One* missing derivative at *one* place is enough to lose the theorem.

::: way A jump at the end

::: figure {x=-1.5..1.5 y=-0.5..2.5}
$x + 1, -1 \le x < 1$ {red}
$P = (-1, 0)$ {blue fixed}
$Q = (1, 0)$ {blue fixed}
$\overline{P Q}$ {blue thin}
It has a derivative everywhere between, but it jumps down at the last place.
:::

Between the ends the slope is $1$ all the time. The line has the slope $0$. Now it was not a missing derivative that did it, but the one word *ends included*.

:::

These are not illustrations of the theorem but proofs of something else: one example that fails is enough to show that an assumption cannot be left out.

::: question A function has a corner somewhere between $a$ and $b$. Can the slope of the line nevertheless occur?

- [x] Yes, it can. The theorem just does not promise it.
- [ ] No. Without the assumption the claim is false.

::: hint

Put a corner into a curve far away from the place $c$.

::: right

A theorem says what is certain if its assumptions hold. If they do not, it says nothing, neither yes nor no.

::: wrong

*If it rains, the street is wet.* It does not rain. Is the street dry?

:::

## When both ends come together

Let the interval go from $1$ to $1 + e$, with the length $e = 2$ {0.01..3}. The line has the slope $m = \frac{f(1 + e) - f(1)}{e}$, now $m =$, and $f'(1) =$.

::: when $e > 0.1$

The place $c$ can be anywhere between the ends. [Let them come together](ockmere:e=0.01).

::: otherwise

Now there is hardly any room for $c$, and the slope of the line can hardly be anything else than $f'(1)$. If $f'$ is continuous, this becomes exact in the limit. The mean value theorem is the bridge from the slope at a place to what the function does over a distance, and most of calculus goes over it.

:::

::: question For $f(x) = x^2$ from $1$ to $5$: which place $c$ does the theorem promise?

::: answer $3$

::: hint

The line has the slope $\frac{25 - 1}{4}$, and the derivative is $2 c$.

::: right

It is the middle, as for every parabola.

::: wrong

Solve $2 c = \frac{25 - 1}{5 - 1}$.

:::
