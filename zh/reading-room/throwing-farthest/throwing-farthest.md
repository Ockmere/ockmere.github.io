# 怎样抛得最远

## 没有空气的时候

以速度 $v = 30$ {5..60}、仰角 $\alpha = 45^\circ$ {5..85} 抛出一个球，重力加速度是 $g = 9.81$。如果没有空气，落地的距离可以直接写出来：

$$
W(\alpha) = \frac{v^2 \sin(2\alpha)}{g}
$$

所以 $45^\circ$ 抛得最远，距离是 $W(45^\circ) =$ 米。

## 有空气的时候

空气的阻力与速度的平方成正比，方向与速度相反。设它的大小由 $k = 0.01$ {0..0.05} 决定：

$$
\begin{aligned}
\ddot{P} &= (0, -g) - k \lvert \dot{P} \rvert \dot{P} \\
P(0) &= (0, 0), \quad \dot{P}(0) = (v \cos \alpha, v \sin \alpha) \\
y_P &= 0 \Rightarrow \operatorname{stop}
\end{aligned}
$$

最后一行说：球一落地，计算就停止。这个方程没有简单的公式解，只能一步一步地算。虚线是没有空气时的抛物线，实线是算出来的轨迹。拖动上面的数，看看它们怎样变化；时间是 $t = 0$ {0..4}。

::: figure {equal x=0..95 y=0..40}
$x \tan \alpha - \frac{g x^2}{2 v^2 \cos^2 \alpha}$ {quiet dashed "没有空气"}
$P(u), 0 \le u \le 10$ {blue "有空气"}
$P(t)$ {red ""}
1. $t \to 4$ {4s steady}
:::

落地的时刻 $S$ 满足 $y_P(S) = 0, S \approx 4$，算出来是 $S =$ 秒；那时球飞了 $x_P(S) =$ 米。

## 哪个角度最好

$45^\circ$ 还是最好的吗？把抛出的距离看成仰角的函数：

$$
T(\alpha) = \max_{0 \le t \le 10} x_P(t)
$$

它的最大值在哪里，哪里就是最好的仰角：

$$
\beta = \operatorname{argmax}_{20^\circ \le \alpha \le 60^\circ} T(\alpha)
$$

结果是 $\beta =$，能抛 $T(\beta) =$ 米；而用 $45^\circ$ 只能抛 $T(45^\circ) =$ 米。

::: figure {x=5..85 y=0..100}
$W(1^\circ x)$ {quiet dashed "没有空气"}
$T(1^\circ x)$ {blue "有空气"}
$(\frac{\beta}{1^\circ}, T(\beta))$ {red "最远"}
横轴是仰角（度），纵轴是距离（米）。
:::

空气越密，最好的角度就越低：球飞得越久，被拦得越多。阻力 $k$ 变成 $0$，角度又回到 $45^\circ$。
