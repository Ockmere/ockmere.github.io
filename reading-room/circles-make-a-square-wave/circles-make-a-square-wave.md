# Circles make a square wave

## Wheels on wheels

A big wheel turns once. On its rim sits a wheel a third as large that turns three times as fast, on that one a wheel a fifth as large and five times as fast. How high does the last point stand?

::: figure {x=-2.6..9 y=-2..2 plain}
$t = 0$ {0..12.566}
$O = (0, 0)$ {fixed quiet}
$r = \frac{4}{\pi}$
$A = r (\cos t, \sin t)$ {quiet ""}
$B = A + \frac{r}{3} (\cos 3t, \sin 3t)$ {quiet ""}
$C = B + \frac{r}{5} (\cos 5t, \sin 5t)$ {quiet ""}
$D = C + \frac{r}{7} (\cos 7t, \sin 7t)$ {red ""}
$\operatorname{circle}(O, A)$ {quiet}
$\operatorname{circle}(A, B)$ {quiet}
$\operatorname{circle}(B, C)$ {quiet}
$\operatorname{circle}(C, D)$ {quiet}
$\overline{OA}$
$\overline{AB}$
$\overline{BC}$
$\overline{CD}$
$h(s) = r (\sin s + \frac{\sin 3s}{3} + \frac{\sin 5s}{5} + \frac{\sin 7s}{7})$ {hidden}
$y = h(t - x + 2.6), x \ge 2.6$ {red}
$W = (2.6, h(t))$ {red ""}
$\overline{DW}$ {dashed thin}
1. The paper runs to the right, and the height of the point draws a wave on it. $t \to 4\pi$ {16s steady}
Four wheels, and almost a square.
:::

## More and more

::: figure {x=-3.5..3.5 y=-1.6..1.6}
$n = 1$ {1..25}
$y = \operatorname{sgn}(\sin x)$ {dashed quiet}
$y = \sum_{k=1}^{n} \frac{4}{\pi} \frac{\sin((2k-1) x)}{2k-1}$ {red}
1. One wave after the other is added. $n \to 5$ {4s steady}
2. The flat parts become flat. $n \to 25$ {5s steady}
3. Beside the jump something stays. {2s x=0..0.6 y=0.6..1.4}
:::

With $n =$ waves the sum reaches $\frac{4}{\pi} \sum_{k=1}^{n} \frac{\sin((2k-1) \frac{\pi}{2n})}{2k-1} =$ beside the jump. The overshoot becomes narrower with every wave, but not lower: it goes to $\frac{2}{\pi} \int_0^\pi \frac{\sin x}{x} \, dx =$. This is Gibbs' phenomenon.
