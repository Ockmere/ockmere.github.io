# The Second Sunset {#sunset}

The sun has just set. Climb, and it comes back.

From $h = 300$ {0..1500} feet above the sea, it stays for another $t(h) =$ seconds.

Try it [standing on the beach](ockmere:h=6), from [a lighthouse](ockmere:h=101), or from [the roof of the Empire State Building](ockmere:h=1250).

## Why it comes back

The Earth is a ball with a radius of $R = 20903520$ feet, so the sea bends away from you. The higher your eyes, the farther its edge sinks below the level line:

$$
\delta(h) = \arccos \frac{R}{R + h}
$$

The sky turns once in a day of $86400$ seconds. That gives the sun this long to follow:

$$
t(h) = 86400 \cdot \frac{\delta(h)}{2 \pi}
$$

::: figure {h=0..1500 y=0..180}
$t(h)$
$(h, t(h))$ {red}
Seconds of sunlight left, by the height of your eyes in feet.
:::

# Two squares and a third {#circle}

::: figure {plain x=-5.4..5.4 y=-4.1..5}
$A = (-2, 0)$ {fixed}
$B = (2, 0)$ {fixed}
$c = \operatorname{circle}(\operatorname{midpoint}(A, B), B)$ {quiet ""}
$C = c(2.2)$
$F = \operatorname{foot}(C, \overline{AB})$ {hidden}
$P = \operatorname{rotate}(C, A, 90^\circ)$ {hidden}
$Q = \operatorname{rotate}(C, B, -90^\circ)$ {hidden}
$\operatorname{polygon}(C, A, P, P + C - A)$ {red fill ""}
$\operatorname{polygon}(C, B, Q, Q + C - B)$ {blue fill ""}
$\operatorname{polygon}(A, F, F - (0, 4), (-2, -4))$ {red fill ""}
$\operatorname{polygon}(F, B, (2, -4), F - (0, 4))$ {blue fill ""}
$\angle ACB$
:::

$|AC|^2 + |BC|^2 =$

$|AC|^2 =$

$|BC|^2 =$

# How it comes to rest {#rest}

Let go of a swing with the brake at $\gamma = 0.25$ {0..4}.

[It swings past its resting place, a little less each time.](ockmere:when 0 < \gamma < 2)[It comes home as fast as it can without passing it.](ockmere:when \gamma = 2)[It swings forever.](ockmere:when \gamma = 0)[It creeps back.](ockmere:otherwise)

Try [no brake at all](ockmere:\gamma=0), [air](ockmere:\gamma=0.1), [oil](ockmere:\gamma=2), and [honey](ockmere:\gamma=4).

$$
\ddot{x} = -2 \gamma \dot{x} - 4 x, \quad x(0) = 1, \quad \dot{x}(0) = 0
$$

# How far one can see ahead {#ahead}

Say you know the angle to $n = 3$ {1..10} decimals.

Two equal weights hang on two weightless rods. Let $\alpha = 120^\circ$ {5..175}, and let go.

$$
\begin{aligned}
2\ddot{\theta} + \ddot{\varphi}\cos(\theta-\varphi) + \dot{\varphi}^2\sin(\theta-\varphi) + 2g\sin\theta &= 0, & \theta(0) &= \alpha, & \dot{\theta}(0) &= 0 \\
\ddot{\varphi} + \ddot{\theta}\cos(\theta-\varphi) - \dot{\theta}^2\sin(\theta-\varphi) + g\sin\varphi &= 0, & \varphi(0) &= \alpha, & \dot{\varphi}(0) &= 0
\end{aligned}
$$

$g = 9.81$

::: figure {x=0..40 y=-2.3..2.3}
$\sin\theta(\tau) + \sin\varphi(\tau), 0 \le \tau \le 40$ {red ""}
How far to the side the lower weight is, second by second.
:::

# One number, nine languages {#languages}

$$s(t) = b e^{-\beta t} \cos(\omega t)$$

$b = 1.2${0..2}, $\beta = 0.15${0..1.2}, $\omega_0 = 2${0.5..5}

$$\omega = \sqrt{\omega_0^2 - \beta^2}$$

After ten seconds it stands at $s(10) =$ meters.

十秒之后，它停在$s(10) =$米处。

十秒後の位置は$s(10) =$メートルです。

Al cabo de diez segundos se encuentra en $s(10) =$ metros.

Au bout de dix secondes, elle se trouve à $s(10) =$ mètre.

Nach zehn Sekunden befindet sie sich bei $s(10) =$ Metern.

Через десять секунд качели находятся на отметке $s(10) =$ метра.

وبعد عشر ثوانٍ تكون عند $s(10) =$ متر.

दस सेकंड बाद वह $s(10) =$ मीटर पर होता है।
