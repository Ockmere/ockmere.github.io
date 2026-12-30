# 立体几何三题

图中的点都可以拖动，数值随之改变。

## 三棱锥的外接球

三棱锥 $P\text{-}ABC$ 中，$PA \perp$ 平面 $ABC$，$PA = 2$，$AB = 2$，$AC = 2$，$\angle BAC = 90^\circ$。求外接球的半径 $R$。

::: figure {space plain view=-34,14}
$A = (0, 0, 0)$
$B = (2, 0, 0)$
$C = (0, 2, 0)$
$P = (0, 0, 2)$
$\operatorname{pyramid}(A, B, C, P)$ {""}
$O = \operatorname{circumcenter}(A, B, C, P)$ {red}
$\operatorname{sphere}(O, |OA|)$ {clear blue ""}
$\overline{OA}$ {red "$R$"}
$|OA|$
:::

三条棱 $AB$、$AC$、$AP$ 两两垂直，把三棱锥补成一个正方体，外接球的直径就是正方体的体对角线：$2 R = \sqrt{2^2 + 2^2 + 2^2}$，所以 $R = \sqrt 3$。

## 二面角

正方体 $ABCD\text{-}EFGH$ 的棱长为 $2$。求平面 $BDE$ 与底面 $ABCD$ 所成的二面角。

::: figure {space plain view=-112,22}
$A = (0, 0, 0)$
$B = (2, 0, 0)$
$C = (2, 2, 0)$
$D = (0, 2, 0)$
$E = (0, 0, 2)$
$\operatorname{box}(A, C + E)$ {""}
$\operatorname{polygon}(B, D, E)$ {red ""}
$M = \operatorname{midpoint}(B, D)$
$\overline{AM}$
$\overline{EM}$ {red}
$\theta = \angle AME$
$\tan \theta$
:::

取 $BD$ 的中点 $M$。$AM \perp BD$，$EM \perp BD$，所以 $\angle AME$ 就是这个二面角的平面角，$\tan \theta = \frac{EA}{AM} = \frac{2}{\sqrt 2} = \sqrt 2$。

## 过三点的截面

在正方体的三条棱上各取一点 $X$、$Y$、$Z$。过这三点的平面把正方体切成两块，截面是几边形？拖动三个点，看它怎样从三角形变成四边形、五边形和六边形。

::: figure {space plain view=-58,20}
$K = \operatorname{cube}((0, 0, 0), 2)$ {""}
$X = (1, -1, 0.2)$
$Y = (-0.2, 1, 1)$
$Z = (-1, -0.4, -1)$
$S = \operatorname{plane}(X, Y, Z)$ {hidden}
$K \cap S$ {red}
$\operatorname{area}(K \cap S)$
:::
