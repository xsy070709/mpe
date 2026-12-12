# 附录　期末模拟复习十题

本组模拟题供自测，涵盖常微分方程、积分变换、弦振动与圆盘边值问题。题目与参考解答可相互跳转。

## 一、常微分方程

### 题 01　一阶线性方程的初值问题

在 $x>0$ 上求下列初值问题的解，并验证它满足方程和初值。

$$
y'+\frac2x y=x^2,\qquad y(1)=2.
$$

[查看解答](#01_1)

### 题 02　解在无穷远处的极限

设 $f$ 在 $[x_0,+\infty)$ 上连续，$\lim_{x\to+\infty}f(x)=A$ 为有限数。对方程

$$
y'+\alpha y=f(x),\qquad \alpha\in\mathbb R\setminus\{0\},
$$

证明当 $\alpha>0$ 时，所有解都趋于 $A/\alpha$。当 $\alpha<0$ 时，恰有一个解趋于 $A/\alpha$，并写出这个解应满足的初值。

[查看解答](#02_1)

### 题 03　由已知解求另一个线性无关解

设 $p,q$ 连续，已知 $y''+p(x)y'+q(x)y=0$ 的一个解 $y_1$，它在所讨论区间上处处非零。求与 $y_1$ 线性无关的解 $y_2$，并验证线性无关性。

再对 $x^2y''-3xy'+4y=0$，利用已知解 $y_1=x^2$ 求第二个解，设 $x>0$。

[查看解答](#03_1)

### 题 04　周期外力与周期解

设 $n$ 为正整数，$f$ 为连续的 $2\pi$ 周期函数。求关于 $f$ 的充要条件，使得

$$
y''+n^2y=f(x)
$$

的所有解均以 $2\pi$ 为周期。若只要求存在一个这样的解，条件是否改变？

[查看解答](#04_1)

### 题 05　欧拉方程

在 $x>0$ 上讨论 $x^2y''+axy'+by=0$ 的实通解，其中 $a,b$ 为实常数。再求 $x^2y''-xy'+5y=0$ 满足 $y(1)=1$、$y'(1)=3$ 的解。

[查看解答](#05_1)

## 二、积分变换与偏微分方程

### 题 06　傅里叶变换

设 $k>0$，$f(t)=\sin(kt)/t$，并令 $f(0)=k$。按下式求 $F(\lambda)$，其中 $\lambda\in\mathbb R$。端点处按对称主值计算。

$$
F(\lambda)=\frac1{2\pi}\int_{-\infty}^{+\infty}f(t)e^{-i\lambda t}\,dt.
$$

可用 $\int_0^\infty(\sin bt)/t\,dt=(\pi/2)\operatorname{sgn}b$。

[查看解答](#06_1)

### 题 07　拉普拉斯变换

设 $t\ge0$ 时 $f(t)=te^{-2t}\sin 3t$，$t<0$ 时 $f(t)=0$。求单边拉普拉斯变换 $F(p)$ 及其收敛半平面。

[查看解答](#07_1)

### 题 08　达朗贝尔公式

设 $x\in\mathbb R,\ t>0,\ a>0$。求无限长弦的位移，结果中不保留积分。

$$
u_{tt}-a^2u_{xx}=0,\qquad u(x,0)=e^x,\qquad u_t(x,0)=x^2.
$$

[查看解答](#08_1)

### 题 09　两端固定弦的分离变量法

长为 $\ell$、波速为 $a$ 的弦满足 $u_{tt}-a^2u_{xx}=0$，两端固定，即 $u(0,t)=u(\ell,t)=0$。由分离变量法求初位移为 $\varphi(x)$、初速度为 $\psi(x)$ 时的级数解，并求下列初值对应的位移。

$$
\varphi(x)=h\sin\frac{\pi x}{\ell},\qquad
\psi(x)=v\sin\frac{2\pi x}{\ell}.
$$

[查看解答](#09_1)

### 题 10　极坐标下的拉普拉斯方程

设 $R>0$。在 $0<r<R$ 内求解 $r^2u_{rr}+ru_r+u_{\theta\theta}=0$。设 $u$ 关于 $\theta$ 以 $2\pi$ 为周期，在圆心有界，且 $u(R,\theta)=2+3\cos2\theta-\sin3\theta$。再将边界值换成一般连续周期函数 $g(\theta)$，写出泊松积分公式。

[查看解答](#10_1)

## 三、参考解答

### 解答 01　一阶线性方程的初值问题

**积分因子把左端化成一个导数**

设 $y'+p(x)y=q(x)$，$y(x_0)=y_0$。取 $P(x)=\int_{x_0}^x p(s)\,ds$，则 $P(x_0)=0$。乘以 $e^{P(x)}$ 后，有

$$
\bigl(e^{P(x)}y(x)\bigr)'=e^{P(x)}q(x).
$$

从 $x_0$ 积分到 $x$，得到

$$
\boxed{y(x)=e^{-P(x)}\left[y_0+\int_{x_0}^x q(t)e^{P(t)}\,dt\right]}.
$$

**例　求解 $y'+(2/x)y=x^2$，$y(1)=2$**

本题的积分因子为

$$
e^{P(x)}=\exp\left(\int_1^x\frac2s\,ds\right)=e^{2\ln x}=x^2.
$$

乘入方程，右端也要乘 $x^2$，于是

$$
(x^2y)'=x^4,\qquad x^2y(x)-2=\int_1^x t^4\,dt=\frac{x^5-1}5.
$$

所以

$$
\boxed{y(x)=\frac{x^3}5+\frac{9}{5x^2}},\qquad x>0.
$$

**检验。** 将 $x=1$ 代入得 $y(1)=2$。再由 $y'=3x^2/5-18/(5x^3)$ 可见，代回左端后两个 $x^{-3}$ 项相消，剩下 $x^2$。

**换一个函数**

若 $y'+2xy=2x$，$y(0)=3$，则积分因子变为 $e^{x^2}$。注意右端恰为指数中 $x^2$ 的导数，故

$$
e^{x^2}y=3+\int_0^x 2te^{t^2}\,dt=2+e^{x^2},\qquad y=1+2e^{-x^2}.
$$

[返回第 1 题](#01)

### 解答 02　解在无穷远处的极限

设 $y'+\alpha y=f(x)$，$f(x)\to A$。记 $D(x)=e^{\alpha(x-x_0)}$，由积分因子法，

$$
y(x)=\frac{y(x_0)+\displaystyle\int_{x_0}^x f(t)D(t)\,dt}{D(x)}.
$$

**正系数时，初值的影响逐渐消失**

若 $\alpha>0$，分母趋于正无穷，且 $D'=\alpha D\ne0$。用分母趋于无穷的洛必达法则，有

$$
\lim_{x\to\infty}y(x)=\lim_{x\to\infty}\frac{f(x)D(x)}{\alpha D(x)}=\frac A\alpha .
$$

此处不要求分子一定趋于无穷。特别地，$A=0$ 时仍成立。

**负系数时，先确定唯一可能的初值**

若 $\alpha<0$，则 $D(x)\to0$。由于 $f$ 连续且有有限极限，$f$ 有界，所以 $\int_{x_0}^\infty f(t)D(t)\,dt$ 绝对收敛。若解有有限极限，则分子必须趋于零，故

$$
\boxed{y(x_0)=-\int_{x_0}^{\infty} f(t)e^{\alpha(t-x_0)}\,dt}.
$$

**存在性。** 取此初值，分子化为尾积分的相反数。对 $0/0$ 型极限使用洛必达法则，

$$
y_*(x)=\frac{-\displaystyle\int_x^\infty f(t)D(t)\,dt}{D(x)}
\longrightarrow\lim_{x\to\infty}\frac{f(x)D(x)}{\alpha D(x)}=\frac A\alpha.
$$

**唯一性。** 任一其他解与它的差满足 $z'+\alpha z=0$，故

$$
y(x)-y_*(x)=Ce^{-\alpha(x-x_0)}.
$$

当 $C\ne0$ 时，右端的绝对值趋于无穷。因此恰有一个解有有限极限，该极限就是 $A/\alpha$。

[返回第 2 题](#02)

### 解答 03　由已知解构造第二个解

**降阶与 Wronskian 行列式**

已知 $y_1''+py_1'+qy_1=0$，在 $y_1\ne0$ 的区间内令 $y_2=y_1v$。代入并消去含 $v$ 的项，

$$
0=(y_1''+py_1'+qy_1)v+(2y_1'+py_1)v'+y_1v''.
$$

令 $z=v'$，得到一阶齐次方程。记 $P(x)=\int_{x_0}^xp(s)\,ds$，则

$$
z'+\left(2\frac{y_1'}{y_1}+p\right)z=0,
\qquad z=C\frac{e^{-P(x)}}{y_1^2(x)}.
$$

取 $C=1$，再令 $v(x_0)=0$，积分即得

$$
\boxed{y_2(x)=y_1(x)\int_{x_0}^{x}\frac{e^{-P(t)}}{y_1^2(t)}\,dt}.
$$

验证线性无关性只需算

$$
W[y_1,y_2]=y_1y_2'-y_1'y_2=y_1^2v'=e^{-P(x)}\ne0.
$$

也可以从 $W'=-pW$ 出发，取 $W(x_0)=1$，再用 $(y_2/y_1)'=W/y_1^2$ 直接积分。这与降阶得到的公式相同。

**例　已知 $x^2y''-3xy'+4y=0$ 的解 $y_1=x^2$**

先除以 $x^2$，得到 $p(x)=-3/x$。取 $x_0=1$，则 $e^{-P(t)}=t^3$，所以

$$
\boxed{y_2=x^2\int_1^x\frac{t^3}{t^4}\,dt=x^2\ln x}.
$$

直接计算也有 $W=x^3$。改变积分下限只会给 $y_2$ 加上 $y_1$ 的常数倍，不影响线性无关性。

[返回第 3 题](#03)

### 解答 04　周期外力的充要条件

设 $n\in\mathbb N^+$，$f$ 连续且以 $2\pi$ 为周期。对 $y''+n^2y=f(x)$，所有解都以 $2\pi$ 为周期的充要条件是

$$
\boxed{\int_0^{2\pi}f(t)\cos nt\,dt=0,\qquad
\int_0^{2\pi}f(t)\sin nt\,dt=0}.
$$

**一个周期后，位移和导数都要复原**

齐次通解 $C_1\cos nx+C_2\sin nx$ 已具有周期 $2\pi$，所以只需考察零初值特解。设 $A(x)=\int_0^xf(t)\cos nt\,dt$，$B(x)=\int_0^xf(t)\sin nt\,dt$。利用正弦差角公式，

$$
\begin{aligned}
y_*(x)&=\frac1n\int_0^x\sin[n(x-t)]f(t)\,dt
=\frac{\sin nx}{n}A(x)-\frac{\cos nx}{n}B(x),\\
y_*'(x)&=\cos nx\,A(x)+\sin nx\,B(x).
\end{aligned}
$$

**必要性。** 若有一个周期解，减去它的齐次部分，$y_*$ 也以 $2\pi$ 为周期。由于 $y_*(0)=y_*'(0)=0$，必须有

$$
y_*(2\pi)=-B(2\pi)/n=0,\qquad y_*'(2\pi)=A(2\pi)=0.
$$

**充分性。** 若两个积分都为零，则 $y_*(x+2\pi)$ 和 $y_*(x)$ 满足相同方程，在 $x=0$ 处也有相同的函数值和导数。由初值唯一性，两者恒等。再加上任意齐次解，周期性仍成立。因此，存在一个周期解与所有解均为周期解的条件相同。等价地，外力的第 $n$ 阶傅里叶系数 $a_n=b_n=0$。

**条件不满足时会怎样**

由被积函数的周期性，$A(x+2\pi)=A(x)+A(2\pi)$，$B$ 同理。对任何解，平移 $j$ 个周期后有

$$
y(x+2j\pi)-y(x)=\frac jn\bigl[A(2\pi)\sin nx-B(2\pi)\cos nx\bigr].
$$

若有一个积分非零，总能选到使括号非零的 $x$，故每个解都无界。例如 $f=\cos nx$ 时 $y_*=x\sin(nx)/(2n)$。它在整周期处位移为零，但导数没有复原。

[返回第 4 题](#04)

### 解答 05　欧拉方程与特征根

设 $x>0$。方程 $x^2y''+axy'+by=0$ 中，求导降低的幂次刚好由前面的 $x$ 补回，故试取 $y=x^\lambda$。由

$$
xy'=\lambda x^\lambda,\qquad x^2y''=\lambda(\lambda-1)x^\lambda
$$

可得特征方程及判别式

$$
\boxed{\lambda^2+(a-1)\lambda+b=0},\qquad \Delta=(a-1)^2-4b.
$$

**三类实通解**

| 特征根 | 实通解 |
| :--- | :--- |
| 不同实根 $\lambda_1,\lambda_2$ | $C_1x^{\lambda_1}+C_2x^{\lambda_2}$ |
| 二重实根 $\lambda_0$ | $x^{\lambda_0}(C_1+C_2\ln x)$ |
| 共轭复根 $\alpha\pm i\beta$ | $x^\alpha(C_1\cos(\beta\ln x)+C_2\sin(\beta\ln x))$ |

令 $s=\ln x$，$Y(s)=y(e^s)$，则 $xy'=Y'$，$x^2y''=Y''-Y'$。原方程变为 $Y''+(a-1)Y'+bY=0$，所以重根产生的因子 $s$ 在换回后就是 $\ln x$。

**例　求解 $x^2y''-xy'+5y=0$**

特征方程为 $\lambda^2-2\lambda+5=0$，根为 $1\pm2i$，所以

$$
y=x\bigl[C_1\cos(2\ln x)+C_2\sin(2\ln x)\bigr].
$$

记 $H(s)=C_1\cos2s+C_2\sin2s$，则 $y=xH(\ln x)$，从而 $y'=H(\ln x)+H'(\ln x)$。利用 $y(1)=1$ 和 $y'(1)=3$，

$$
C_1=1,\qquad C_1+2C_2=3,\qquad C_2=1.
$$

故所求解为

$$
\boxed{y=x\bigl[\cos(2\ln x)+\sin(2\ln x)\bigr]}.
$$

[返回第 5 题](#05)

### 解答 06　傅里叶变换的直接计算

正变换取 $F(\lambda)=\frac1{2\pi}\int_{\mathbb R} f(t)e^{-i\lambda t}\,dt$。若 $f$ 为实偶函数，只保留余弦项。若为实奇函数，只保留正弦项，系数为 $-i/\pi$。

**例　求 $\sin(kt)/t$ 的变换，$k>0$**

函数为偶函数。先在对称区间上积分，再令区间无限扩大。由积化和差公式，

$$
\begin{aligned}
F(\lambda)
&=\frac1\pi\int_0^\infty \frac{\sin kt\cos\lambda t}{t}\,dt\\
&=\frac1{2\pi}\int_0^\infty
\frac{\sin[(k+\lambda)t]+\sin[(k-\lambda)t]}{t}\,dt\\
&=\frac14\bigl[\operatorname{sgn}(k+\lambda)+\operatorname{sgn}(k-\lambda)\bigr].
\end{aligned}
$$

当 $|\lambda|<k$ 时，两项都为正。当 $|\lambda|>k$ 时，两项异号。在 $|\lambda|=k$ 处，恰好一个正弦项恒为零，另一个仍给出 $\pi/2$。因此

$$
\boxed{F(\lambda)=\begin{cases}
1/2,&|\lambda|<k,\\
1/4,&|\lambda|=k,\\
0,&|\lambda|>k.
\end{cases}}
$$

端点处原复积分的两个单侧虚部分别发散，以上取值来自对称主值。还可用反演检验归一化系数，矩形谱面积为 $2k\cdot(1/2)=k=f(0)$。

**换成指数函数**

若 $f(t)=e^{-b|t|}$，$b>0$，仍利用偶性，将余弦写成复指数的实部，

$$
F(\lambda)=\frac1\pi\operatorname{Re}\int_0^\infty e^{-(b-i\lambda)t}\,dt
=\frac1\pi\operatorname{Re}\frac1{b-i\lambda}
=\boxed{\frac{b}{\pi(b^2+\lambda^2)}}.
$$

若改给矩形脉冲 $f(t)=1$（$|t|<T$），区间以外为零，则 $F(\lambda)=\sin(\lambda T)/(\pi\lambda)$，并由极限得 $F(0)=T/\pi$。

[返回第 6 题](#06)

### 解答 07　拉普拉斯变换的直接计算

设 $f(t)=te^{-2t}\sin3t$，$t\ge0$。单边变换的积分从零开始，直接代入定义，

$$
F(p)=\int_0^\infty te^{-(p+2)t}\sin3t\,dt .
$$

记 $s=p+2$。由于 $|te^{-st}\sin3t|\le t e^{-\operatorname{Re}(s)t}$，在 $\operatorname{Re}s>0$ 内积分绝对收敛。

**先算不带因子 $t$ 的积分**

将 $\sin3t$ 写成复指数的差，有

$$
\begin{aligned}
G(s)&=\int_0^\infty e^{-st}\sin3t\,dt\\
&=\frac1{2i}\left(\frac1{s-3i}-\frac1{s+3i}\right)
=\frac3{s^2+9}.
\end{aligned}
$$

**对参数求导产生因子 $t$**

因为 $\partial_s e^{-st}=-te^{-st}$，在收敛半平面内可对积分求导，所以

$$
\int_0^\infty te^{-st}\sin3t\,dt=-G'(s)=\frac{6s}{(s^2+9)^2}.
$$

代回 $s=p+2$ 得

$$
\boxed{F(p)=\frac{6(p+2)}{\bigl[(p+2)^2+9\bigr]^2}},\qquad \operatorname{Re}p>-2.
$$

边界上指数衰减消失，振荡项还乘有 $t$，通常的无穷积分不收敛。若 $p$ 只取实数，条件就写成 $p>-2$。

**从同一个结果得到其他变换**

若 $\mathcal L\{g\}=G(p)$，则乘上 $e^{-bt}$ 相当于把 $p$ 换成 $p+b$，乘上 $t$ 相当于对 $p$ 求导后取负号。例如

$$
\mathcal L\{t\cos3t\}=-\frac{d}{dp}\frac p{p^2+9}
=\frac{p^2-9}{(p^2+9)^2},\qquad \operatorname{Re}p>0.
$$

[返回第 7 题](#07)

### 解答 08　达朗贝尔公式

对无限长弦 $u_{tt}-a^2u_{xx}=0$，给定 $u(x,0)=\varphi(x)$ 和 $u_t(x,0)=\psi(x)$。在波速 $a>0$ 时，

$$
\boxed{u(x,t)=\frac{\varphi(x+at)+\varphi(x-at)}{2}
+\frac1{2a}\int_{x-at}^{x+at}\psi(s)\,ds}.
$$

初位移取两个端点的平均值。初速度要在两端点之间积分，再除以 $2a$。积分变量 $s$ 是初始时刻的空间坐标。

**例　初位移为 $e^x$，初速度为 $x^2$**

**位移项。** 分别把 $x+at$ 和 $x-at$ 代入指数函数，

$$
\frac12\bigl(e^{x+at}+e^{x-at}\bigr)=e^x\cosh(at).
$$

**速度项。** 将 $\psi(s)=s^2$ 代入积分，展开立方差，

$$
\begin{aligned}
\frac1{2a}\int_{x-at}^{x+at}s^2\,ds
&=\frac{(x+at)^3-(x-at)^3}{6a}\\
&=\frac{6x^2at+2a^3t^3}{6a}
=x^2t+\frac{a^2t^3}3.
\end{aligned}
$$

两项相加即得

$$
\boxed{u(x,t)=e^x\cosh(at)+x^2t+\frac{a^2t^3}{3}}.
$$

**检验。** $u_t=ae^x\sinh(at)+x^2+a^2t^2$，故 $u_t(x,0)=x^2$。再求导，$u_{tt}=a^2e^x\cosh(at)+2a^2t=a^2u_{xx}$。

**换成三角函数**

若 $\varphi(x)=\cos2x$、$\psi(x)=\sin3x$，利用和差化积可得

$$
u(x,t)=\cos2x\cos(2at)+\frac{\sin3x}{3a}\sin(3at).
$$

[返回第 8 题](#08)

### 解答 09　两端固定弦的分离变量法

设 $u_{tt}=a^2u_{xx}$，$u(0,t)=u(\ell,t)=0$。先求满足边界条件的乘积解 $u=XT$，再由初始条件确定各振型的系数。

**从边界条件求允许的波数**

分离变量得

$$
\frac{X''}{X}=\frac{T''}{a^2T}=-\lambda,\qquad
\begin{cases}
X''+\lambda X=0,\quad X(0)=X(\ell)=0,\\
T''+a^2\lambda T=0.
\end{cases}
$$

空间方程乘 $X$ 并分部积分，有 $\lambda\int_0^\ell X^2dx=\int_0^\ell (X')^2dx$。若右端为零，则 $X$ 为常数，由固定端条件知 $X\equiv0$，所以非零实振型要求 $\lambda>0$。

令 $k=\sqrt\lambda$。左端条件使 $X=C\sin kx$，右端要求 $\sin k\ell=0$。于是

$$
k_n=\frac{n\pi}{\ell},\qquad\lambda_n=k_n^2,\qquad
\omega_n=ak_n,\qquad n=1,2,\ldots
$$

**用初位移和初速度分别投影**

求解时间方程并叠加各项，

$$
u(x,t)=\sum_{n=1}^\infty(A_n\cos\omega_nt+B_n\sin\omega_nt)\sin k_nx.
$$

令 $t=0$，$\varphi$ 与 $\psi$ 的正弦系数分别为 $A_n$ 和 $\omega_nB_n$。由 $\int_0^\ell\sin^2 k_nx\,dx=\ell/2$ 及不同振型的正交性，

$$
\boxed{\begin{aligned}
A_n&=\frac2\ell\int_0^\ell\varphi(x)\sin k_nx\,dx,\\
B_n&=\frac2{n\pi a}\int_0^\ell\psi(x)\sin k_nx\,dx .
\end{aligned}}
$$

**代入给定初值。** 只有 $A_1=h$ 和 $B_2=v/\omega_2$ 可能非零，因此

$$
u=h\cos\frac{\pi at}{\ell}\sin\frac{\pi x}{\ell}
+\frac{v\ell}{2\pi a}\sin\frac{2\pi at}{\ell}\sin\frac{2\pi x}{\ell}.
$$

[返回第 9 题](#09)

### 解答 10　极坐标下的拉普拉斯方程

题设方程 $r^2u_{rr}+ru_r+u_{\theta\theta}=0$ 是 $\Delta u=0$ 在 $r>0$ 时乘以 $r^2$ 的结果。令 $u(r,\theta)=P(r)\Theta(\theta)$，分离变量得

$$
-\frac{\Theta''}{\Theta}=\frac{r^2P''+rP'}{P}=\lambda .
$$

**角向周期性决定径向幂次**

要求 $\Theta$ 和 $\Theta'$ 均以 $2\pi$ 为周期。对 $\Theta''+\lambda\Theta=0$，负本征值对应的指数解不能满足周期条件。零本征值给出常数，正本征值为 $n^2$，对应 $\cos n\theta,\sin n\theta$。

径向方程 $r^2P''+rP'-n^2P=0$ 正是第 5 题的欧拉方程。试取 $P=r^s$，得到 $s^2-n^2=0$。因此

$$
P_0=C_0+D_0\ln r,\qquad
P_n=C_nr^n+D_nr^{-n}\quad(n\ge1).
$$

**区域决定保留哪些项。** 在圆盘内要求圆心有界，故舍去 $\ln r$ 及所有 $r^{-n}$。在圆环 $R_1<r<R_2$ 内，两类径向解都要保留，再用两条边界条件定系数。

**将圆周上的每一项延拓到圆盘内**

若 $u(R,\theta)=2+3\cos2\theta-\sin3\theta$，常数保持不变，二阶和三阶角向分量分别乘 $(r/R)^2$ 和 $(r/R)^3$，故

$$
\boxed{u(r,\theta)=2+3\left(\frac rR\right)^2\cos2\theta
-\left(\frac rR\right)^3\sin3\theta}.
$$

**检验。** 令 $r=R$ 得到原边界函数。令 $r\to0$ 时非零阶项都消失，圆心值为 $2$，恰好是圆周上边界值的平均数。

若边界给成 $\cos^2\theta$，先写成 $(1+\cos2\theta)/2$。它在圆内的解为 $[1+(r/R)^2\cos2\theta]/2$，常数项不会随半径衰减。

**圆盘上的泊松积分公式**

设 $g$ 是连续的 $2\pi$ 周期函数，求在圆内调和、在闭圆盘上连续且满足 $u(R,\theta)=g(\theta)$ 的函数。记 $\rho=r/R$，则 $0\le\rho<1$。

由圆心有界性，径向第 $n$ 阶只需保留 $\rho^n$。将边界的傅里叶系数代入解的级数，

$$
\begin{aligned}
u(r,\theta)&=\frac{a_0}{2}
+\sum_{n=1}^\infty\rho^n(a_n\cos n\theta+b_n\sin n\theta),\\
a_n&=\frac1\pi\int_0^{2\pi}g(\phi)\cos n\phi\,d\phi,\qquad
b_n=\frac1\pi\int_0^{2\pi}g(\phi)\sin n\phi\,d\phi.
\end{aligned}
$$

固定 $\rho<1$ 时几何级数绝对收敛，可交换求和与积分。用余弦差角公式合并同阶项，

$$
u=\frac1{2\pi}\int_0^{2\pi}g(\phi)
\left[1+2\sum_{n=1}^\infty\rho^n\cos n(\theta-\phi)\right]d\phi .
$$

令 $\gamma=\theta-\phi$。利用几何级数，方括号等于

$$
1+2\operatorname{Re}\frac{\rho e^{i\gamma}}{1-\rho e^{i\gamma}}
=\frac{1-\rho^2}{1-2\rho\cos\gamma+\rho^2}.
$$

代回即得圆盘上的泊松积分公式

$$
\boxed{
u(r,\theta)=\frac1{2\pi}\int_0^{2\pi}
\frac{R^2-r^2}{R^2-2Rr\cos(\theta-\phi)+r^2}\,g(\phi)\,d\phi}.
$$

**圆心与边界**

在 $r=0$ 处，积分核等于 $1$，因而 $u(0)=\frac1{2\pi}\int_0^{2\pi}g(\phi)\,d\phi$。当 $r\uparrow R$ 时，核向 $\phi=\theta$ 附近集中，积分趋于 $g(\theta)$。不能先把 $r=R$ 直接代进被积函数。

这里的泊松积分公式求解圆盘上的拉普拉斯方程。若方程另含非零源项 $\Delta u=f$，则需先求一个特解，再对剩余调和函数使用上述公式。

[返回第 10 题](#10)
