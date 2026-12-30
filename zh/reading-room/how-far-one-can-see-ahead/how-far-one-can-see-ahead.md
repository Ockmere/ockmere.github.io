# 能望多远

一只单摆，再添一只，然后是一个问号。

## 走不准的钟

长为 $\ell = 1$ {0.2..2} 米的细杆，一端悬着重物，在 $\alpha = 100^\circ$ {5..179} 处放手。它所服从的定律，以及把 $\sin \varphi$ 换成 $\varphi$ 之后剩下的那一条，分别是

$$
\ddot{\theta} = -\frac{g}{\ell} \sin \theta, \quad \theta(0) = \alpha, \quad \dot{\theta}(0) = 0
$$

$$
\ddot{\varphi} = -\frac{g}{\ell} \varphi, \quad \varphi(0) = \alpha, \quad \dot{\varphi}(0) = 0
$$

其中 $g = 9.81$，时间为 $t = 0$ {0..10}。

::: figure {plain x=-2.2..2.2 y=-1.3..1.3}
$O = (0, 0)$ {fixed quiet ""}
$P = \ell (\sin \theta(t), -\cos \theta(t))$ {red trace=0.6s ""}
$Q = \ell (\sin \varphi(t), -\cos \varphi(t))$ {blue ""}
$\overline{O P}$ {red}
$\overline{O Q}$ {blue thin}
1. $t \to 10$ {10s steady}
红摆守的是原来的定律，蓝摆守的是简化之后的。
:::

::: figure {x=0..10 y=-2.5..2.5}
$\theta(t)$ {red}
$\varphi(t)$ {blue}
$(t, \theta(t))$ {red}
$(t, \varphi(t))$ {blue}
偏角随时间的变化。起初难分彼此，随后各走各的。
:::

从越远的地方放手，摆一个来回就越久。教科书里那句“周期与振幅无关”，只在振幅很小时才说得过去。简化的定律给出的周期总是 $2 \pi \sqrt{\frac{\ell}{g}} =$ 秒；真实的周期可以由解直接量出。细杆第一次竖直向下，恰好过去四分之一：$\theta(a) = 0, a \approx 0.5$，所以周期是 $4 a =$ 秒。

## 再添一根杆

第二个重物悬在第一个下面。不必推导角度的方程：两个物体各自下落，两根杆各自守住长度，如此而已。

$$
\begin{aligned}
\ddot{A} &= (0, -g), & |O A| &= 1, & A(0) &= (1, 0), & \dot{A}(0) &= (0, 0) \\
\ddot{B} &= (0, -g), & |A B| &= 1, & B(0) &= (1, 1), & \dot{B}(0) &= (0, 0) \\
\ddot{C} &= (0, -g), & |O C| &= 1, & C(0) &= (1, 0), & \dot{C}(0) &= (0, 0) \\
\ddot{D} &= (0, -g), & |C D| &= 1, & D(0) &= (1, 1), & \dot{D}(0) &= (10^{-n}, 0)
\end{aligned}
$$

第二对与第一对同时起步，只多受了一点轻推，每秒 $10^{-n}$ 米，$n = 6$ {1..12}。时间为 $s = 0$ {0..20}。

::: figure {plain x=-3.6..3.6 y=-2.1..2.1}
$O = (0, 0)$ {fixed quiet ""}
$K = A(s)$ {blue ""}
$L = B(s)$ {blue "" trace=1s}
$M = C(s)$ {red ""}
$N = D(s)$ {red "" trace=1s}
$\overline{O K}$ {blue}
$\overline{K L}$ {blue}
$\overline{O M}$ {red}
$\overline{M N}$ {red}
1. $s \to 20$ {20s steady}
:::

::: figure {x=0..20 y=1e-13..10 logy}
$|B(t) - D(t)|$ {violet}
$10^{-n}$ {quiet}
$x = s$ {quiet}
两者相距多远。在这样的刻度上，向上的直线意味着：每过同样长的时间，差距就扩大同样的倍数。
:::

图上说某一刻之后不可预测，这话并非修辞。计算保留大约十六位有效数字，而每过一秒，就要失去其中的一些。开头准确一千倍，不过多换来几秒。

所谓混沌，并不是没有规律。规律一行就能写完，只是谁也望不到它的远处。
