# 第二章 常微分方程

## 第一节 一阶常微分方程

### 一、配方法回顾

对于一元二次方程

$$
x^2+px+q=0,
$$

配方得

$$
\left(x+\frac p2\right)^2
=\frac{p^2}{4}-q
=\frac{p^2-4q}{4},
$$

从而

$$
x=-\frac p2\pm\frac{\sqrt{p^2-4q}}2.
$$

### 二、一阶线性常微分方程

设 $p,q$ 在区间 $I$ 上连续，$x_0\in I$。考虑方程及初始条件

$$
y'+p(x)y=q(x),\qquad y(x_0)=y_0.
$$

利用乘积求导公式，有

$$
\begin{aligned}
\left(ye^{\int p\,dx}\right)'
&=y'e^{\int p\,dx}+yp\,e^{\int p\,dx}\\
&=e^{\int p\,dx}(y'+py)\\
&=q\,e^{\int p\,dx}.
\end{aligned}
$$

因此，两边同乘积分因子

$$
e^{\int_{x_0}^{x}p(t)\,dt},
$$

便可将方程写成

$$
\left[y(x)e^{\int_{x_0}^{x}p(t)\,dt}\right]'
=q(x)e^{\int_{x_0}^{x}p(t)\,dt}.
$$

两边从 $x_0$ 到 $x$ 积分：

$$
\left.
y(t)e^{\int_{x_0}^{t}p(s)\,ds}
\right|_{x_0}^{x}
=
\int_{x_0}^{x}
q(t)e^{\int_{x_0}^{t}p(s)\,ds}\,dt.
$$

于是

$$
y(x)e^{\int_{x_0}^{x}p(t)\,dt}-y(x_0)
=
\int_{x_0}^{x}
q(t)e^{\int_{x_0}^{t}p(s)\,ds}\,dt,
$$

得到初值问题的解

$$
\boxed{
y(x)=
\frac{
y(x_0)+
\displaystyle\int_{x_0}^{x}
q(t)e^{\int_{x_0}^{t}p(s)\,ds}\,dt
}{
e^{\int_{x_0}^{x}p(t)\,dt}
}.
}
$$

将初值 $y(x_0)$ 换为任意常数 $C$，得到通解

$$
\boxed{
y(x)=
\frac{
C+
\displaystyle\int_{x_0}^{x}
q(t)e^{\int_{x_0}^{t}p(s)\,ds}\,dt
}{
e^{\int_{x_0}^{x}p(t)\,dt}
},
\qquad C\text{ 为任意常数}.
}
$$

### 三、三个特解之间的关系

若 $y_{p1}(x)$、$y_{p2}(x)$、$y_{p3}(x)$ 是上述一阶线性方程的三个特解，证明

$$
\frac{y_{p3}(x)-y_{p2}(x)}
{y_{p3}(x)-y_{p1}(x)}
=A,
$$

其中 $A$ 为常数。

由解的表达式，

$$
y_{pk}(x)=
\frac{
y_{pk}(x_0)+
\displaystyle\int_{x_0}^{x}
q(t)e^{\int_{x_0}^{t}p(s)\,ds}\,dt
}{
e^{\int_{x_0}^{x}p(t)\,dt}
},
\qquad k=1,2,3.
$$

两两相减，公共的积分项消去：

$$
y_{p3}(x)-y_{p2}(x)
=
\frac{y_{p3}(x_0)-y_{p2}(x_0)}
{e^{\int_{x_0}^{x}p(t)\,dt}},
$$

$$
y_{p3}(x)-y_{p1}(x)
=
\frac{y_{p3}(x_0)-y_{p1}(x_0)}
{e^{\int_{x_0}^{x}p(t)\,dt}}.
$$

因此

$$
\boxed{
\frac{y_{p3}(x)-y_{p2}(x)}
{y_{p3}(x)-y_{p1}(x)}
=
\frac{y_{p3}(x_0)-y_{p2}(x_0)}
{y_{p3}(x_0)-y_{p1}(x_0)}
=A.
}
$$

比值要求分母不为零，即 $y_{p3}(x_0)\ne y_{p1}(x_0)$。由上式，这也保证 $y_{p3}(x)-y_{p1}(x)$ 在所讨论的区间内不为零。

### 四、常系数方程的渐近行为

设 $f$ 连续且 $\lim_{x\to+\infty}f(x)=A$ 为有限数。考虑 $y'+\alpha y=f(x)$，其中 $\alpha$ 为非零实常数。积分因子法给出

$$
y(x)=\frac{y(x_0)+\displaystyle\int_{x_0}^xf(t)e^{\alpha(t-x_0)}\,dt}{e^{\alpha(x-x_0)}}.
$$

**当 $\alpha>0$ 时，所有解都趋于同一极限。** 分母趋于正无穷，分子与分母的导数之比为 $f(x)/\alpha$。由分母趋于无穷的洛必达法则，

$$
\lim_{x\to+\infty}y(x)=\lim_{x\to+\infty}\frac{f(x)}{\alpha}=\frac A\alpha .
$$

初值相差 $C$ 的两个解之差为 $Ce^{-\alpha(x-x_0)}$，随 $x$ 增大而消失。

**当 $\alpha<0$ 时，只有一个初值给出有界解。** 此时分母趋于零。由于 $f$ 有界，分子中的积分绝对收敛。若要使解有界，分子必须同时趋于零，故

$$
\boxed{y(x_0)=-\int_{x_0}^\infty f(t)e^{\alpha(t-x_0)}\,dt}.
$$

取这个初值，原式的分子只剩尾积分的相反数。再次使用洛必达法则可得

$$
y(x)=\frac{-\displaystyle\int_x^\infty f(t)e^{\alpha(t-x_0)}\,dt}{e^{\alpha(x-x_0)}}
\longrightarrow \frac A\alpha .
$$

若初值偏离上述值 $C\ne0$，解中便多出指数增长项 $Ce^{-\alpha(x-x_0)}$，这也证明了有界解的唯一性。

## 第二节 二阶常微分方程

### 一、从指数解到通解

对于二阶线性齐次方程 $y''+p(x)y'+q(x)y=0$，先看实常系数情形 $p=\alpha$、$q=\beta$。试取 $y=e^{\lambda x}$，则 $y'=\lambda y$、$y''=\lambda^2y$，代入即得

$$
(\lambda^2+\alpha\lambda+\beta)e^{\lambda x}=0
\quad\Longrightarrow\quad
\boxed{\lambda^2+\alpha\lambda+\beta=0}.
$$

指数函数始终不为零，因而求解微分方程转化为求解这个特征方程。记 $\Delta=\alpha^2-4\beta$，按判别式分类。

**两个不同实根。** 当 $\Delta>0$ 时，$\lambda_{1,2}=(-\alpha\pm\sqrt\Delta)/2$。两个解 $y_1=e^{\lambda_1x}$、$y_2=e^{\lambda_2x}$ 的比值为 $e^{(\lambda_2-\lambda_1)x}$，不是常数，所以它们线性无关。利用齐次方程的叠加性质，通解为 $C_1y_1+C_2y_2$。

**一个二重实根。** 记重根为 $\lambda_0=-\alpha/2$。重复取 $e^{\lambda_0x}$ 不能得到第二个独立解；可取 $y_2=xe^{\lambda_0x}$。它与 $y_1=e^{\lambda_0x}$ 的比值是 $x$，故两解线性无关，通解为 $(C_1+C_2x)e^{\lambda_0x}$。

**一对共轭复根。** 当 $\Delta<0$ 时，将两根记为 $a\pm iw$，其中 $a=-\alpha/2$、$w=\sqrt{-\Delta}/2>0$。先用复指数表示解，再利用欧拉公式：

$$
\begin{aligned}
y&=e^{ax}\bigl(Ae^{iwx}+Be^{-iwx}\bigr)\\
 &=e^{ax}\bigl[(A+B)\cos wx+i(A-B)\sin wx\bigr].
\end{aligned}
$$

把常数重新组合为 $C_1=A+B$、$C_2=i(A-B)$，便得到实函数形式。求实值解时可取 $B=\overline A$，此时 $C_1,C_2$ 均为实数。

| 特征根 | 两个线性无关的解 | 通解 |
| :--- | :--- | :--- |
| $\lambda_1\ne\lambda_2\in\mathbb R$ | $e^{\lambda_1x},\ e^{\lambda_2x}$ | $C_1e^{\lambda_1x}+C_2e^{\lambda_2x}$ |
| 二重根 $\lambda_0$ | $e^{\lambda_0x},\ xe^{\lambda_0x}$ | $(C_1+C_2x)e^{\lambda_0x}$ |
| $a\pm iw$ | $e^{ax}\cos wx,\ e^{ax}\sin wx$ | $e^{ax}(C_1\cos wx+C_2\sin wx)$ |

### 二、两个初值怎样确定一个解

通解中有两个待定常数，对应两个初始条件：

$$
y(x_0)=y_0,\qquad y'(x_0)=y_1.
$$

把 $y=C_1y_1(x)+C_2y_2(x)$ 代入，就得到关于 $C_1,C_2$ 的线性方程组：

$$
\begin{pmatrix}
y_1(x_0)&y_2(x_0)\\
y_1'(x_0)&y_2'(x_0)
\end{pmatrix}
\begin{pmatrix}C_1\\C_2\end{pmatrix}
=
\begin{pmatrix}y_0\\y_1\end{pmatrix}.
$$

只要系数行列式不为零，两个常数便被唯一确定。例如，对两个不同的实特征根，

$$
W(x)=y_1y_2'-y_1'y_2=(\lambda_2-\lambda_1)e^{(\lambda_1+\lambda_2)x}\ne0.
$$

**例：简谐振动。** 对 $y''+k^2y=0$（$k>0$），通解为 $C_1\cos kx+C_2\sin kx$；用初值直接写出则为

$$
y(x)=y_0\cos k(x-x_0)+\frac{y_1}{k}\sin k(x-x_0).
$$

把 $y$ 与 $y'$ 分别作为横、纵坐标，便得到相平面中的运动轨迹。对非零简谐振动，

$$
(y')^2+k^2y^2=y_1^2+k^2y_0^2,
$$

所以相轨迹是一条椭圆。经过一个周期 $T=2\pi/k$，位置与导数同时回到初值：

$$
y(x_0+T)=y(x_0),\qquad y'(x_0+T)=y'(x_0).
$$

![简谐振动的相轨迹；箭头表示自变量增大的方向。](assets/ode-phase.png)

图 2.1　$y=\cos 2x$ 的相轨迹。

### 三、从解的形式看增长与振荡

实特征根对应指数函数。随着 $x\to+\infty$，$\lambda>0$ 时 $e^{\lambda x}$ 增长，$\lambda<0$ 时衰减。若两个根一正一负，通解便同时含有增长与衰减的成分；这一情形对应 $\beta<0$。若 $\beta=0,\alpha>0$，两根为 $0,-\alpha$，于是 $y=C_1+C_2e^{-\alpha x}$。

对于共轭复根 $a\pm iw$，把通解写成振幅与相位的形式：

$$
y(x)=e^{ax}(C_1\cos wx+C_2\sin wx)
=Ae^{ax}\cos(wx-\varphi),
\qquad A=\sqrt{C_1^2+C_2^2}.
$$

三角函数决定振荡，指数因子决定振幅包络 $Ae^{ax}$：$a>0$ 时振幅增长，$a=0$ 时振幅不变，$a<0$ 时振幅衰减。

![指数因子引起的振幅增长、等幅与衰减。](assets/ode-oscillation.png)

图 2.2　$y=e^{ax}\cos 2x$。虚线为包络 $y=\pm e^{ax}$；各图独立设定纵轴范围。

**向一个方向衰减，并不等于在整条实轴上有界。** 例如 $e^{-x}$ 在 $x\to+\infty$ 时趋于零，却在 $x\to-\infty$ 时无界。对实常系数方程 $y''+\alpha y'+\beta y=0$，所有解在整条实轴上有界，要求两个特征根都是非零纯虚数，即

$$
\boxed{\alpha=0,\qquad\beta>0}.
$$

此时方程化为简谐振动方程；若 $\alpha=\beta=0$，通解含有 $C_2x$，仍不能保证所有解有界。

**振幅与函数极限。** 振幅包络增长时，非零振荡解仍会反复经过零点，因此不能据此断言 $|y(x)|\to+\infty$。

### 四、Wronskian 行列式

回到变系数方程 $y''+p(x)y'+q(x)y=0$。以下设 $p,q$ 在区间 $I$ 上连续。对于同一方程的两个解 $y_1,y_2$，定义 **Wronskian 行列式**

$$
W(x)=
\begin{vmatrix}
y_1(x)&y_2(x)\\
y_1'(x)&y_2'(x)
\end{vmatrix}
=y_1y_2'-y_1'y_2.
$$

它正是用两个初值确定线性组合系数时出现的行列式。虽然其中含有两个解，$W$ 本身却满足一个很简单的一阶方程。

**沿着原方程求导。** 将行列式的两行分别求导，可得

$$
\begin{aligned}
W'
&=\begin{vmatrix}y_1'&y_2'\\y_1'&y_2'\end{vmatrix}
 +\begin{vmatrix}y_1&y_2\\y_1''&y_2''\end{vmatrix}\\
&=y_1y_2''-y_1''y_2\\
&=y_1(-py_2'-qy_2)-(-py_1'-qy_1)y_2\\
&=-p(y_1y_2'-y_1'y_2)=-pW.
\end{aligned}
$$

其中含 $q$ 的两项相消。因此 $W'+pW=0$；沿用一阶方程的积分因子法，

$$
\left[W(x)e^{\int_{x_0}^{x}p(t)\,dt}\right]'=0,
$$

得到 **Abel 公式**

$$
\boxed{W(x)=W(x_0)e^{-\int_{x_0}^{x}p(t)\,dt}}.
$$

指数因子始终不为零，所以 $W$ 在整个区间内只有两种可能：处处为零，或处处不为零。判断两个解是否线性无关，只需检查一个点：

$$
\boxed{y_1,y_2\text{ 线性无关}\quad\Longleftrightarrow\quad W(x_0)\ne0}.
$$

若 $W(x_0)=0$，两个初值向量线性相关，便存在不全为零的 $C_1,C_2$，使 $z=C_1y_1+C_2y_2$ 满足 $z(x_0)=z'(x_0)=0$。由初值唯一性，$z\equiv0$，故两解线性相关。反过来，线性相关的两个解，其行列式显然恒为零。

### 五、基本解组与初值问题

对于 $p,q$ 连续的二阶线性方程，给定任意 $x_0\in I$ 及两个初值 $y(x_0)=y_0$、$y'(x_0)=y_1$，都存在唯一的解。齐次方程的解还具有叠加性质：两个解的任意常系数线性组合仍是解。

因此可分别选取满足下列初值的两个解：

$$
\begin{array}{c|cc}
&y(x_0)&y'(x_0)\\\hline
\varphi_1&1&0\\
\varphi_2&0&1
\end{array}
$$

它们的 $W(x_0)=1$，故在整个区间内线性无关，称为一组**基本解组**。给定初值的解就是

$$
\boxed{y(x)=y_0\varphi_1(x)+y_1\varphi_2(x)}.
$$

理由是：右端满足原方程，也恰好满足给定初值，由唯一性便与所求解相同。这也说明，任何一组基本解组 $y_1(x),y_2(x)$ 都能表示全部解：$y=C_1y_1+C_2y_2$。

**例：不含 $y$ 项的方程。** 对 $y''+p(x)y'=0$，常数函数 $y_1=1$ 是一个解。令 $y'=\eta$，再利用一阶齐次方程求解：

$$
\eta'+p\eta=0
\quad\Longrightarrow\quad
\eta(x)=C_2e^{-\int_{x_0}^{x}p(t)\,dt}.
$$

积分一次便得到通解

$$
\boxed{y(x)=C_1+C_2\int_{x_0}^{x}e^{-\int_{x_0}^{t}p(s)\,ds}\,dt}.
$$

取 $\varphi_1=1$、$\varphi_2=\int_{x_0}^{x}e^{-\int_{x_0}^{t}p(s)\,ds}\,dt$，就恰好得到上述单位初值的基本解组。因而给定初值时，直接有 $C_1=y_0$、$C_2=y_1$。

### 六、由已知解构造另一解

设已知 $y''+p(x)y'+q(x)y=0$ 的一个非零解 $y_1(x)$，求一个与它线性无关的解。在 $y_1$ 不为零的区间内，令

$$
y(x)=y_1(x)v(x).
$$

这一代换把已知的解提取出来，只需求剩下的因子 $v$。展开导数并代入原方程：

$$
\begin{aligned}
y'&=y_1'v+y_1v',\\
y''&=y_1''v+2y_1'v'+y_1v'',\\
0&=\underbrace{(y_1''+py_1'+qy_1)}_{=0}v
 +(2y_1'+py_1)v'+y_1v''.
\end{aligned}
$$

由于 $y_1$ 已经满足原方程，不含导数的 $v$ 项消去。令 $u=v'$，便把方程降为一阶：

$$
u'+\left(p+2\frac{y_1'}{y_1}\right)u=0
\quad\Longrightarrow\quad
u(x)=C\,\frac{e^{-\int_{x_0}^{x}p(t)\,dt}}{y_1^2(x)}.
$$

取 $C=1$，再积分并乘回 $y_1$，就得到所求的另一个解：

$$
\boxed{y_2(x)=y_1(x)\int_{x_0}^{x}
\frac{e^{-\int_{x_0}^{t}p(s)\,ds}}{y_1^2(t)}\,dt}.
$$

它与 $y_1$ 是否线性无关，可以直接用 Wronskian 检验。记积分为 $v(x)$，则

$$
\begin{aligned}
W[y_1,y_2]
&=y_1(y_1'v+y_1v')-y_1'(y_1v)\\
&=y_1^2v'=e^{-\int_{x_0}^{x}p(t)\,dt}\ne0.
\end{aligned}
$$

因此 $y_1,y_2$ 构成基本解组，通解为 $y=C_1y_1+C_2y_2$。这里要求分母中的 $y_1$ 不为零；若已知解存在零点，应先在不含其零点的区间内使用此积分公式。

### 七、初值常数与 Wronskian 方法

在已知解 $y_1$ 不为零的区间内，记

$$
P(x)=\int_{x_0}^{x}p(t)\,dt,\qquad
\Phi(x)=\int_{x_0}^{x}\frac{e^{-P(t)}}{y_1^2(t)}\,dt.
$$

由降阶法已经得到 $y_2=y_1\Phi$。若保留代换 $y=y_1v$ 中的初值，降阶方程给出

$$
v'(x)=v'(x_0)\frac{y_1^2(x_0)}{y_1^2(x)}e^{-P(x)}.
$$

再积分并乘回 $y_1$，就得到包含两个初值常数的表达式：

$$
\boxed{y(x)=y_1(x)\bigl[v(x_0)+v'(x_0)y_1^2(x_0)\Phi(x)\bigr]}.
$$

若 $v'(x_0)=0$，所得解只是 $y_1$ 的常数倍。取 $v(x_0)=0$、$v'(x_0)=1/y_1^2(x_0)$，便有 $y_2=y_1\Phi$。

**直接从 Wronskian 出发。** 也可以不展开二阶导数，而把待求解记为 $\bar y$，并令

$$
W(x)=W[y_1,\bar y]=y_1\bar y'-y_1'\bar y.
$$

Abel 公式给出 $W(x)=W(x_0)e^{-P(x)}$。除以 $y_1$ 后，原问题转化为关于 $\bar y$ 的一阶线性方程：

$$
\bar y'-\frac{y_1'}{y_1}\bar y
=\frac{W(x_0)e^{-P(x)}}{y_1}.
$$

取积分因子 $y_1(x_0)/y_1(x)$，乘入方程并约去常数 $y_1(x_0)$，得到

$$
\left(\frac{\bar y}{y_1}\right)'
=\frac{y_1\bar y'-y_1'\bar y}{y_1^2}
=W(x_0)\frac{e^{-P(x)}}{y_1^2(x)}.
$$

因此

$$
\boxed{\bar y(x)=y_1(x)\left[\frac{\bar y(x_0)}{y_1(x_0)}+W(x_0)\Phi(x)\right]}.
$$

由于 $W'+pW=y_1(\bar y''+p\bar y'+q\bar y)$，所构造的 $\bar y$ 也确实满足原方程。

取 $\bar y(x_0)=0$、$W(x_0)=1$，仍得到 $\bar y=y_1\Phi$。两种方法中的常数通过 $W(x_0)=y_1^2(x_0)v'(x_0)$ 联系起来，给出的是同一组解。

**例　从一个解恢复重根对应的解。** 对 $y''-2y'+y=0$，已知 $y_1=e^x$。取 $x_0=0$，有 $P(t)=-2t$，故

$$
y_2=e^x\int_0^x\frac{e^{2t}}{e^{2t}}\,dt=xe^x.
$$

重根情形中的因子 $x$ 来自一次积分。

### 八、非齐次方程的积分特解

现在考虑非齐次方程

$$
y''+p(x)y'+q(x)y=f(x),
$$

设 $p,q,f$ 在区间 $I$ 上连续，$y_1,y_2$ 是对应齐次方程的一组基本解组，$W=y_1y_2'-y_1'y_2\ne0$。任意两个非齐次解之差满足齐次方程，因此求出一个特解 $y^*$ 后，通解即为 $y=C_1y_1+C_2y_2+y^*$。

**将常数变为待定函数。** 令 $y^*=c_1(x)y_1(x)+c_2(x)y_2(x)$，并选取辅助条件 $c_1'y_1+c_2'y_2=0$。代回原方程，利用 $y_1,y_2$ 满足齐次方程，得到

$$
\begin{pmatrix}y_1&y_2\\y_1'&y_2'\end{pmatrix}
\begin{pmatrix}c_1'\\c_2'\end{pmatrix}
=\begin{pmatrix}0\\f\end{pmatrix}
\quad\Longrightarrow\quad
c_1'=-\frac{y_2f}{W},\qquad c_2'=\frac{y_1f}{W}.
$$

两式都从 $x_0$ 到 $x$ 积分，就得到一个特解

$$
y^*(x)=-y_1(x)\int_{x_0}^{x}\frac{y_2(t)f(t)}{W(t)}\,dt
+y_2(x)\int_{x_0}^{x}\frac{y_1(t)f(t)}{W(t)}\,dt.
$$

把两个积分合并，定义

$$
D(x,t)=\begin{vmatrix}y_1(t)&y_1(x)\\y_2(t)&y_2(x)\end{vmatrix}
=y_1(t)y_2(x)-y_2(t)y_1(x),
$$

便得到紧凑的积分表达式：

$$
\boxed{y^*(x)=\int_{x_0}^{x}\frac{D(x,t)}{W(t)}f(t)\,dt}.
$$

再由 Abel 公式 $W(t)=W(x_0)e^{-\int_{x_0}^{t}p(s)\,ds}$，通解也可写为

$$
\boxed{
\begin{aligned}
y(x)={}&C_1y_1(x)+C_2y_2(x)\\
&+\frac{1}{W(x_0)}\int_{x_0}^{x}
D(x,t)e^{\int_{x_0}^{t}p(s)\,ds}f(t)\,dt.
\end{aligned}}
$$

这里 $C_1,C_2$ 为任意常数。特解满足 $y^*(x_0)=(y^*)'(x_0)=0$，故常数仍按给定初值确定。令 $K=D/W$，有 $K(t,t)=0$、$K_x(t,t)=1$，对积分求导即可验证初值和原方程。

### 九、Euler 方程

Euler 方程的各项具有相同的幂次结构：

$$
\boxed{x^2y''+axy'+by=0},\qquad a,b\in\mathbb R.
$$

先在 $x>0$ 上求解。试取 $y=x^\lambda$，则 $xy'=\lambda y$、$x^2y''=\lambda(\lambda-1)y$。代入后消去 $x^\lambda$，得到特征方程

$$
\boxed{\lambda^2+(a-1)\lambda+b=0},\qquad
\Delta=(a-1)^2-4b.
$$

**两个不同实根：$\Delta>0$。** 此时

$$
\lambda_{1,2}=\frac{1-a\pm\sqrt\Delta}{2},\qquad
\boxed{y=C_1x^{\lambda_1}+C_2x^{\lambda_2}}.
$$

两个幂函数的比值 $x^{\lambda_2-\lambda_1}$ 不是常数，故它们线性无关。

**二重根：$\Delta=0$。** 令 $r=(1-a)/2$，除 $x^r$ 外，第二个独立解为 $x^r\ln x$，从而

$$
\boxed{y=x^r(C_1+C_2\ln x)}.
$$

**共轭复根：$\Delta<0$。** 令 $r=(1-a)/2$、$\omega=\sqrt{-\Delta}/2$，两根为 $r\pm i\omega$。把 $x^{r\pm i\omega}$ 写为 $x^re^{\pm i\omega\ln x}$，再用欧拉公式组合常数，得到实形式

$$
\boxed{y=x^r\bigl[C_1\cos(\omega\ln x)+C_2\sin(\omega\ln x)\bigr]}.
$$

**对数代换把它化为常系数方程。** 取 $\tau=\ln x$，记 $Y(\tau)=y(e^\tau)$，则 $xy'=Y'$、$x^2y''=Y''-Y'$，所以

$$
Y''+(a-1)Y'+bY=0.
$$

这也解释了三类解与常系数方程之间的对应关系：$e^{\lambda\tau}$ 变为 $x^\lambda$，$\tau e^{r\tau}$ 变为 $x^r\ln x$，正弦、余弦的自变量则变为 $\ln x$。

在 $x<0$ 的区间内，可将各式中的 $x^r$、$\ln x$ 分别换为 $|x|^r$、$\ln|x|$。$x=0$ 是方程的奇点，不能把正、负半轴上的通解不加条件地当作跨越零点的同一个初值问题。

### 十、常系数非齐次方程的积分核

考虑 $y''+ay'+by=f(x)$，其中 $a,b$ 为实常数，$f$ 连续。由于系数不随 $x$ 变化，积分核只依赖差值 $s=x-t$。设 $g$ 满足

$$
g''+ag'+bg=0,\qquad g(0)=0,\quad g'(0)=1,
$$

则零初值特解和通解分别为

$$
\boxed{y^*(x)=\int_{x_0}^{x}g(x-t)f(t)\,dt},\qquad y=y_h+y^*.
$$

事实上，$(y^*)'=\int_{x_0}^x g'(x-t)f(t)\,dt$，再求导得 $(y^*)''=f(x)+\int_{x_0}^x g''(x-t)f(t)\,dt$，从而验证原方程及两个零初值。

**不同实根。** 设 $\lambda_1\ne\lambda_2$ 为特征根，则

$$
g(s)=\frac{e^{\lambda_1s}-e^{\lambda_2s}}{\lambda_1-\lambda_2}.
$$

**二重根。** 若 $\lambda=-a/2$，可取基本解组 $e^{\lambda x},xe^{\lambda x}$；其 Wronskian 为 $e^{2\lambda x}$，于是

$$
g(s)=se^{\lambda s}.
$$

**共轭复根。** 若两根为 $r\pm i\omega$，其中 $r=-a/2$、$\omega=\sqrt{4b-a^2}/2>0$，则

$$
g(s)=e^{rs}\frac{\sin\omega s}{\omega}.
$$

特别地，对 $y''+n^2y=f(x)$，$n>0$，有

$$
\boxed{y=C_1\cos nx+C_2\sin nx+\frac1n\int_{x_0}^x\sin n(x-t)f(t)\,dt}.
$$

也可取复基本解组 $e^{inx},e^{-inx}$，此时 $W=-2in$；将其代入积分特解公式，利用 $e^{i\theta}-e^{-i\theta}=2i\sin\theta$，便得到同一实表达式。

### 十一、周期外力与周期解

设 $f$ 连续且以 $2\pi$ 为周期，考虑

$$
y''+n^2y=f(x),\qquad n\in\mathbb N^+.
$$

取 $y_1=\cos nx,\ y_2=\sin nx$。此时 $W=n$，分子行列式为 $\cos nt\sin nx-\sin nt\cos nx$，于是

$$
y(x)=C_1\cos nx+C_2\sin nx+y^*(x),\qquad
y^*(x)=\frac1n\int_0^x\sin n(x-t)f(t)\,dt.
$$

定义 $A(x)=\int_0^x f(t)\cos nt\,dt$、$B(x)=\int_0^x f(t)\sin nt\,dt$。利用正弦差角公式，零初值特解写为

$$
y^*(x)=\frac{\sin nx}{n}A(x)-\frac{\cos nx}{n}B(x).
$$

求导时含 $f(x)$ 的两项相消，得到

$$
(y^*)'(x)=\cos nx\,A(x)+\sin nx\,B(x).
$$

因此 $y^*(0)=(y^*)'(0)=0$，而一个周期后

$$
y^*(2\pi)=-\frac{B(2\pi)}{n},\qquad (y^*)'(2\pi)=A(2\pi).
$$

齐次解本身都是 $2\pi$ 周期函数，故存在 $2\pi$ 周期解的充要条件是

$$
\boxed{\int_0^{2\pi}f(t)\cos nt\,dt=0,\qquad
\int_0^{2\pi}f(t)\sin nt\,dt=0}.
$$

必要性也可由原方程分别乘 $\cos nx$、$\sin nx$ 后分部积分得到。充分性则来自初值唯一性：在上述条件下，$y(x+2\pi)$ 与 $y(x)$ 满足同一方程且在 $0$ 处具有相同初值，所以处处相等。这里用到了外力 $f$ 的周期性。

**一个周期内积累的变化。** 令

$$
a_n=\frac1\pi\int_0^{2\pi} f(t)\cos nt\,dt,\qquad
b_n=\frac1\pi\int_0^{2\pi} f(t)\sin nt\,dt.
$$

由被积函数的周期性，$A(x+2\pi)-A(x)=\pi a_n$，$B(x+2\pi)-B(x)=\pi b_n$。齐次解在平移一个周期后不变。对任意解重复平移 $j$ 次，得到

$$
\boxed{y(x+2j\pi)-y(x)=\frac{j\pi}{n}\bigl(a_n\sin nx-b_n\cos nx\bigr)}.
$$

若 $a_n=b_n=0$，每个解都以 $2\pi$ 为周期。若其中至少有一个非零，选取一个使括号不为零的 $x$，令 $j\to\infty$，就得到一列绝对值趋于无穷的函数值。故每个解都无界。特别地，仅检查 $y(2j\pi)$ 可能漏掉 $a_n$ 引起的增长。

**例　频率相同的外力。** 取 $f(x)=A_0\cos mx$，$m$ 为正整数。利用三角函数的正交性，$m\ne n$ 时两个积分都为零。直接求得零初值特解

$$
y^*(x)=
\begin{cases}
\dfrac{A_0}{n^2-m^2}\bigl(\cos mx-\cos nx\bigr),&m\ne n,\\[5pt]
\dfrac{A_0 x}{2n}\sin nx,&m=n.
\end{cases}
$$

令实参数 $m\to n$，第一式的分子和分母同时趋于零，对 $m$ 求导取比便得到第二式。共振时，解仍反复过零，但振幅随 $x$ 线性增长。

![同频外力和异频外力下的响应](assets/resonance.png)

图 2.3　取 $A_0=1,\ n=2$。左图为 $m=1$ 的有界响应，右图为 $m=2$ 的共振响应，虚线为 $y=\pm x/4$。

### 十二、RL 电路的受迫响应

电感 $L>0$、电阻 $R>0$ 串联，外加电动势为 $E_0\sin\omega t$，其中 $\omega>0$。电流满足

$$
Lj'+Rj=E_0\sin\omega t,\qquad j(0)=0.
$$

记 $\alpha=R/L$、$\beta=E_0/L$，则 $j'+\alpha j=\beta\sin\omega t$。乘积分因子 $e^{\alpha t}$，从 $0$ 到 $t$ 积分：

$$
j(t)=\beta e^{-\alpha t}\int_0^t e^{\alpha s}\sin\omega s\,ds.
$$

用复指数计算该积分，

$$
\int_0^t e^{\alpha s}\sin\omega s\,ds
=\operatorname{Im}\frac{e^{(\alpha+i\omega)t}-1}{\alpha+i\omega}
=\frac{e^{\alpha t}(\alpha\sin\omega t-\omega\cos\omega t)+\omega}{\alpha^2+\omega^2}.
$$

因此

$$
\boxed{j(t)=\frac{E_0}{R^2+\omega^2L^2}
\left[R\sin\omega t-\omega L\cos\omega t+\omega L e^{-Rt/L}\right]}.
$$

前两项组成稳态响应 $j_{\rm s}=J\sin(\omega t-\varphi)$，其中

$$
J=\frac{E_0}{\sqrt{R^2+\omega^2L^2}},\qquad
\varphi=\arctan\frac{\omega L}{R}.
$$

电流相对电动势滞后 $\varphi$。末项是按时间常数 $\tau=L/R$ 衰减的暂态响应，它使初始电流等于零；充分长时间后，响应趋近稳态。

![RL 电路的完整响应、稳态与暂态。](assets/ode-rl-response.png)

图 2.4　$\alpha=0.6,\ \beta=1,\ \omega=2$ 时的完整电流、稳态与暂态。

## 第三节 Laplace 变换

### 一、定义与收敛半平面

对 $t\ge0$ 的函数 $f$，定义单边 Laplace 变换

$$
\boxed{F(p)=\mathcal L\{f\}(p)=\int_0^\infty f(t)e^{-pt}\,dt},\qquad p=\sigma+i\omega.
$$

研究因果过程时，将 $f$ 在 $t<0$ 处补为零。单点取值不改变积分，微分公式中的初值取右极限 $f(0^+)$。

**一个常用的充分条件。** 若 $f$ 在每个有限区间上分段连续，并且存在实数 $\alpha$ 及常数 $M,T>0$，使

$$
|f(t)|\le Me^{\alpha t}\qquad(t\ge T),
$$

则称 $f$ 为指数阶函数。对 $\sigma>\alpha$，尾积分满足

$$
\int_T^\infty|f(t)e^{-pt}|\,dt
\le M\int_T^\infty e^{-(\sigma-\alpha)t}\,dt<\infty.
$$

所以 $F$ 在半平面 $\operatorname{Re}p>\alpha$ 内绝对收敛，并在其中解析。这个条件是充分条件，实际收敛半平面可以更大；边界是否收敛需另行判断。

例如 $1,t^m,e^{at},\sin\omega t$ 都具有 Laplace 变换。对 $f(t)=e^{t^2}$，任意实数 $\sigma$ 下 $e^{t^2-\sigma t}$ 都不可积，通常的 Laplace 积分不收敛。

**与 Fourier 变换的联系。** 取 $c>\alpha$，令 $g_c(t)=H(t)e^{-ct}f(t)$，其中 $H$ 为单位阶跃函数。按 Fourier 变换约定

$$
\widehat g_c(\omega)=\frac1{2\pi}\int_{-\infty}^\infty g_c(t)e^{-i\omega t}\,dt,
\qquad F(c+i\omega)=2\pi\widehat g_c(\omega).
$$

由 Fourier 反演可知，若 $f$ 在每个有限区间分段光滑，则在连续点 $t>0$，

$$
\boxed{f(t)=\frac1{2\pi i}\int_{c-i\infty}^{c+i\infty}F(p)e^{pt}\,dp}.
$$

路径沿 $\operatorname{Re}p=c$ 竖直向上。在跳跃点反演得到左右极限的平均值。

### 二、线性、平移与尺度变换

以下等式均在相应积分收敛的半平面内成立，记 $F=\mathcal L\{f\}$、$G=\mathcal L\{g\}$。

**线性。** 对常数 $A,B$，积分的线性直接给出

$$
\boxed{\mathcal L\{Af+Bg\}=AF+BG}.
$$

**指数平移。** 将指数因子合并即得

$$
\boxed{\mathcal L\{e^{at}f(t)\}(p)=F(p-a)}.
$$

若 $F$ 在 $\operatorname{Re}p>\alpha$ 收敛，则右式在 $\operatorname{Re}p>\alpha+\operatorname{Re}a$ 收敛。特别地，乘以衰减指数 $e^{-at}$ 会把收敛边界向左移。

**时间延迟。** 对 $h\ge0$，将整个信号向后推迟 $h$，延迟期间取零，则

$$
\boxed{\mathcal L\{H(t-h)f(t-h)\}(p)=e^{-hp}F(p)}.
$$

证明只需把积分下限改为 $h$，再令 $u=t-h$：

$$
\int_h^\infty f(t-h)e^{-pt}\,dt=e^{-hp}\int_0^\infty f(u)e^{-pu}\,du.
$$

例如 $H(t-h)(t-h)$ 的变换为 $e^{-hp}/p^2$。若延迟后的信号写成 $H(t-h)f(t)$，应先把它改写为 $H(t-h)q(t-h)$，其中 $q(u)=f(u+h)$，再使用公式。

**时间尺度。** 对实数 $k>0$，令 $u=kt$，得到

$$
\boxed{\mathcal L\{f(kt)\}(p)=\frac1kF\!\left(\frac pk\right)}.
$$

若原收敛半平面是 $\operatorname{Re}p>\alpha$，变换后可取 $\operatorname{Re}p>k\alpha$。取 $f(t)=\sin t$ 即得 $\mathcal L\{\sin kt\}=k/(p^2+k^2)$。

### 三、微分、积分与乘以时间

**时间微分变为代数运算。** 若 $f$ 在有限区间上绝对连续、$f'$ 分段连续，且 $f,f'$ 均为指数阶，则在足够靠右的半平面内，分部积分给出

$$
\begin{aligned}
\mathcal L\{f'\}
&=[f(t)e^{-pt}]_0^\infty+p\int_0^\infty f(t)e^{-pt}\,dt\\
&=pF(p)-f(0^+).
\end{aligned}
$$

逐次应用，得到

$$
\boxed{\begin{aligned}
\mathcal L\{f'\}&=pF-f(0^+),\\
\mathcal L\{f''\}&=p^2F-pf(0^+)-f'(0^+),\\
\mathcal L\{f^{(n)}\}&=p^nF-\sum_{r=0}^{n-1}p^{n-1-r}f^{(r)}(0^+).
\end{aligned}}
$$

高阶公式要求相应低阶导数具有上述正则性，并能使无穷远端的边界项消失。初值项使单边 Laplace 变换特别适合初值问题。

**时间积分变为除以 $p$。** 令 $q(t)=\int_0^t f(u)\,du$，则 $q(0)=0$、$q'=f$，因而

$$
\boxed{\mathcal L\left\{\int_0^t f(u)\,du\right\}(p)=\frac{F(p)}p}.
$$

若 $f$ 的指数阶为 $\alpha$，可在 $\operatorname{Re}p>\max(\alpha,0)$ 使用这一公式。

**乘以时间变为对 $p$ 求导。** 在收敛半平面内部对参数求导，有

$$
F'(p)=-\int_0^\infty tf(t)e^{-pt}\,dt,
\qquad\boxed{\mathcal L\{t^mf(t)\}=(-1)^mF^{(m)}(p)}.
$$

这里 $m$ 是非负整数。譬如由 $\mathcal L\{1\}=1/p$ 连续求导，立即得到 $\mathcal L\{t^m\}=m!/p^{m+1}$。

### 四、卷积与常用变换

单边卷积定义为

$$
(f*g)(t)=\int_0^t f(u)g(t-u)\,du.
$$

若 $f,g$ 分段连续且为指数阶，则在足够靠右的共同收敛半平面内，绝对收敛允许交换积分次序。取 $v=t-u$ 后，三角区域变为第一象限，故

$$
\begin{aligned}
\mathcal L\{f*g\}
&=\int_0^\infty\int_0^t f(u)g(t-u)e^{-pt}\,du\,dt\\
&=\int_0^\infty\int_0^\infty f(u)g(v)e^{-p(u+v)}\,dv\,du\\
&=F(p)G(p).
\end{aligned}
$$

因此

$$
\boxed{\mathcal L\{f*g\}=FG},\qquad
\boxed{\mathcal L^{-1}\{FG\}=f*g}.
$$

卷积把变换域中的乘积还原为时间域中的积分；前述常系数方程的零初值特解 $\int_0^t g(t-u)f(u)\,du$ 正是卷积。

| $f(t)$，$t\ge0$ | $F(p)$ | 充分收敛条件 |
| :--- | :--- | :--- |
| $1$ | $1/p$ | $\operatorname{Re}p>0$ |
| $t^m$，$m\in\mathbb N_0$ | $m!/p^{m+1}$ | $\operatorname{Re}p>0$ |
| $e^{at}$，$a\in\mathbb R$ | $1/(p-a)$ | $\operatorname{Re}p>a$ |
| $\sin\omega t$ | $\omega/(p^2+\omega^2)$ | $\operatorname{Re}p>0$ |
| $\cos\omega t$ | $p/(p^2+\omega^2)$ | $\operatorname{Re}p>0$ |
| $e^{at}\sin\omega t$ | $\omega/[(p-a)^2+\omega^2]$ | $\operatorname{Re}p>a$ |
| $e^{at}\cos\omega t$ | $(p-a)/[(p-a)^2+\omega^2]$ | $\operatorname{Re}p>a$ |
| $H(t-h)$，$h\ge0$ | $e^{-hp}/p$ | $\operatorname{Re}p>0$ |

表中 $\omega>0$，$a$ 为实数。阶跃函数在跳跃点的单点取值不影响变换。

### 五、用变换求解初值问题

对常系数方程 $y''+ay'+by=f(t)$，给定 $y(0)=y_0$、$y'(0)=v_0$。记 $Y=\mathcal L\{y\}$、$F=\mathcal L\{f\}$，微分公式使原方程化为

$$
(p^2+ap+b)Y=F+(p+a)y_0+v_0.
$$

所以

$$
\boxed{Y(p)=\frac{(p+a)y_0+v_0}{p^2+ap+b}+\frac{F(p)}{p^2+ap+b}}.
$$

第一项确定满足初值的齐次响应，第二项给出外力产生的零初值响应。例如 $a=0,b=n^2$ 时，$\mathcal L^{-1}\{1/(p^2+n^2)\}=\sin nt/n$，卷积定理立刻给出

$$
y(t)=y_0\cos nt+\frac{v_0}{n}\sin nt+
\frac1n\int_0^t\sin n(t-u)f(u)\,du.
$$

**例：RL 电路。** 对 $j'+\alpha j=\beta\sin\omega t$、$j(0)=0$，取 $\alpha>0$。变换后

$$
(p+\alpha)J(p)=\frac{\beta\omega}{p^2+\omega^2},\qquad
J(p)=\frac{\beta\omega}{(p+\alpha)(p^2+\omega^2)}.
$$

作部分分式分解，

$$
J(p)=\frac{\beta}{\alpha^2+\omega^2}
\left[\frac{\omega}{p+\alpha}-\frac{\omega p}{p^2+\omega^2}
+\frac{\alpha\omega}{p^2+\omega^2}\right].
$$

逐项反变换即得

$$
\boxed{j(t)=\frac{\beta}{\alpha^2+\omega^2}
\left[\omega e^{-\alpha t}-\omega\cos\omega t+\alpha\sin\omega t\right]}.
$$

这与积分因子法得到的结果一致。求解的关键步骤是：把初值写入代数方程，求出变换，再用查表、部分分式或卷积进行反演。
