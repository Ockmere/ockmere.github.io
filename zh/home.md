---
lang: zh
---

# 第二次日落 {#sunset}

斜阳已尽，登高又见。

高出海面 $h = 90$ {0..1200} 米，落日便多留 $t(h) =$ 秒。

试试[立于礁石](ockmere:h=3)、[上海之巅](ockmere:h=546)，或是[崂山之巅](ockmere:h=1133)。

## 它为何归来

地球是一个球，半径为 $R = 6371000$ 米，海面因此渐远渐弯。眼睛越高，海天之际便沉得越低，低于水平线的角度是：

$$
\delta(h) = \arccos \frac{R}{R + h}
$$

天穹转过一周，要 $86400$ 秒。太阳追上那条沉下去的线，便需要：

$$
t(h) = 86400 \cdot \frac{\delta(h)}{2 \pi}
$$

::: figure {h=0..1200 y=0..280}
$t(h)$
$(h, t(h))$ {red}
横轴是眼睛高出海面的米数，纵轴是多得的日光，以秒计。
:::

# 两个正方形与第三个 {#circle}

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

# 秋千如何停下来 {#rest}

放开一只秋千，阻尼为 $\gamma = 0.25$ {0..4}。

[往复摆荡，一次轻于一次。](ockmere:when 0 < \gamma < 2)[最快归位，而不越过。](ockmere:when \gamma = 2)[永荡不息。](ockmere:when \gamma = 0)[缓缓归位。](ockmere:otherwise)

试试[毫无阻力](ockmere:\gamma=0)、[空气](ockmere:\gamma=0.1)、[油](ockmere:\gamma=2)，或是[蜜](ockmere:\gamma=4)。

$$
\ddot{x} = -2 \gamma \dot{x} - 4 x, \quad x(0) = 1, \quad \dot{x}(0) = 0
$$

# 能望多远 {#ahead}

设初始角度测准到小数点后 $n = 3$ {1..10} 位，

两根无重的细杆，悬着两个等重的物体。令 $\alpha = 120^\circ$ {5..175}，放手。

$$
\begin{aligned}
2\ddot{\theta} + \ddot{\varphi}\cos(\theta-\varphi) + \dot{\varphi}^2\sin(\theta-\varphi) + 2g\sin\theta &= 0, & \theta(0) &= \alpha, & \dot{\theta}(0) &= 0 \\
\ddot{\varphi} + \ddot{\theta}\cos(\theta-\varphi) - \dot{\theta}^2\sin(\theta-\varphi) + g\sin\varphi &= 0, & \varphi(0) &= \alpha, & \dot{\varphi}(0) &= 0
\end{aligned}
$$

$g = 9.81$

::: figure {x=0..40 y=-2.3..2.3}
$\sin\theta(\tau) + \sin\varphi(\tau), 0 \le \tau \le 40$ {red ""}
下方的重物向一侧偏出多远，逐秒记下。
:::

# 一个数，九种语言 {#languages}

$$s(t) = b e^{-\beta t} \cos(\omega t)$$

$b = 1.2${0..2}, $\beta = 0.15${0..1.2}, $\omega_0 = 2${0.5..5}

$$\omega = \sqrt{\omega_0^2 - \beta^2}$$

十秒之后，它停在$s(10) =$米处。

After ten seconds it stands at $s(10) =$ meters.

十秒後の位置は$s(10) =$メートルです。

Al cabo de diez segundos se encuentra en $s(10) =$ metros.

Au bout de dix secondes, elle se trouve à $s(10) =$ mètre.

Nach zehn Sekunden befindet sie sich bei $s(10) =$ Metern.

Через десять секунд качели находятся на отметке $s(10) =$ метра.

وبعد عشر ثوانٍ تكون عند $s(10) =$ متر.

दस सेकंड बाद वह $s(10) =$ मीटर पर होता है।
