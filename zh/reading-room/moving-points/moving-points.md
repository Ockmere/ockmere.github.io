# 动点问题

## 矩形边上的动点

矩形 $ABCD$ 中，$AB = 4$，$BC = 3$。点 $P$ 从 $A$ 出发，以每秒 1 个单位的速度沿 $A \to B \to C \to D$ 运动。设运动时间为 $t = 0$ {0..11} 秒，$\triangle APD$ 的面积怎样变化？

::: figure {plain x=-0.8..4.8 y=-0.8..3.8}
$A = (0, 0)$ {fixed}
$B = (4, 0)$ {fixed}
$C = (4, 3)$ {fixed}
$D = (0, 3)$ {fixed}
$\operatorname{polygon}(A, B, C, D)$
$P = (\min(t, 4, 11 - t), \max(0, \min(t - 4, 3)))$ {red}
$\operatorname{polygon}(A, P, D)$ {red fill}
1. $P$ 在 $AB$ 上：底 $AD$ 不变，高 $AP$ 越来越长，面积均匀增大。$t \to 4$ {4s steady}
2. $P$ 在 $BC$ 上：高始终是 4，面积不变。$t \to 7$ {3s steady}
3. $P$ 在 $CD$ 上：高越来越短，面积均匀减小到 0。$t \to 11$ {4s steady}
拖动 $t$，或者一步一步地看。
:::

$S(x) = \begin{cases} \frac{3x}{2} & 0 \le x \le 4 \\ 6 & 4 < x \le 7 \\ \frac{3(11 - x)}{2} & 7 < x \le 11 \end{cases}$

::: figure {x=0..11.5 y=0..7}
$y = S(x)$
$T = (t, S(t))$ {red}
面积随时间变化的图象。上图中的 $P$ 走到哪里，这里的点就走到哪里。
:::

此刻面积为 $S(t) =$。

## 圆周运动的影子

一个点在圆上匀速转动。从侧面照来平行光，它在墙上的影子上下往复：这就是简谐运动。

::: figure {plain x=-1.6..8 y=-1.5..1.5}
$\varphi = 0$ {0..12.566}
$O = (0, 0)$ {fixed quiet}
$\operatorname{circle}(O, 1)$
$Q = (\cos\varphi, \sin\varphi)$ {blue}
$\overline{OQ}$
$M = (1.8, \sin\varphi)$ {red}
$\overline{QM}$ {dashed thin}
$\overline{(1.8, -1.3) (1.8, 1.3)}$ {quiet}
$y = \sin(\varphi - x + 1.8), 1.8 \le x \le 1.8 + \varphi$ {red}
1. 影子在两端走得慢，在中间走得快。$\varphi \to 2\pi$ {6s steady}
2. 再转一圈，波形重复一次。$\varphi \to 4\pi$ {6s steady}
圆周运动与正弦曲线。
:::
