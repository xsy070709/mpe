# 第三章 弦振动与分离变量法

一根弦被拨动后，扰动沿弦向两侧传播。若弦足够长，在反射波到达前，某一点的运动只由附近的初始状态决定。若两端固定，反射不断发生，整根弦又只能以某些特定的频率作简谐振动。这两种描述都来自同一个波动方程。

## 第一节　无限长弦的初值问题

### 一、从受力平衡到波动方程

设均匀细弦的线密度为 $\rho$，张力大小为 $S$，横向位移为 $u(x,t)$。当斜率很小时，张力的横向分量近似为 $S u_x$。忽略阻尼和横向外力，对 $[x,x+\Delta x]$ 上的弦段应用牛顿第二定律，

$$
\rho\,\Delta x\,u_{tt}(x,t)\simeq S\bigl[u_x(x+\Delta x,t)-u_x(x,t)\bigr].
$$

除以 $\Delta x$ 并取极限，得到一维波动方程

$$
\boxed{u_{tt}-a^2u_{xx}=0},\qquad a=\sqrt{S/\rho}>0.
$$

初始位移 $\varphi$ 和初始速度 $\psi$ 分别给出 $u(x,0)=\varphi(x)$、$u_t(x,0)=\psi(x)$。在整条实轴上不另设端点条件。

### 二、特征线与达朗贝尔公式

引入 $\xi=x+at$、$\eta=x-at$，把 $u(x,t)$ 写成 $U(\xi,\eta)$。由链式法则，

$$
\partial_t=a(\partial_\xi-\partial_\eta),\qquad
\partial_x=\partial_\xi+\partial_\eta,\qquad
u_{tt}-a^2u_{xx}=-4a^2U_{\xi\eta}.
$$

由 $U_{\xi\eta}=0$ 先后积分，得 $u(x,t)=F(x+at)+G(x-at)$。第一项的波形向左移动，第二项向右移动。代入两条初始条件，

$$
F(x)+G(x)=\varphi(x),\qquad a[F'(x)-G'(x)]=\psi(x).
$$

将第二式从 $x-at$ 积到 $x+at$，再利用第一式消去 $F,G$，得到达朗贝尔公式

$$
\boxed{u(x,t)=\frac{\varphi(x+at)+\varphi(x-at)}2+
\frac1{2a}\int_{x-at}^{x+at}\psi(s)\,ds}.
$$

对 $\varphi\in C^2(\mathbb R)$、$\psi\in C^1(\mathbb R)$，上式给出经典解。初位移只需取区间两端的值，初速度则要在整个区间上积分。这一区别来自初始条件中对 $F-G$ 给出的是导数。

![特征线与依赖区间](assets/characteristic.png)

图 3.1　从观测点沿两条特征线回溯到初始时刻，得到依赖区间 $[x-at,x+at]$。区间以外的初始扰动尚未传到该点。

### 例 1　指数初位移与多项式初速度

设 $\varphi(x)=e^x$、$\psi(x)=x^2$，求无限长弦的位移。分别计算两项，

$$
\begin{aligned}
\frac{e^{x+at}+e^{x-at}}2 &=e^x\cosh(at),\\
\frac1{2a}\int_{x-at}^{x+at}s^2\,ds
&=\frac{(x+at)^3-(x-at)^3}{6a}
=x^2t+\frac{a^2t^3}{3}.
\end{aligned}
$$

因而

$$
\boxed{u(x,t)=e^x\cosh(at)+x^2t+\frac{a^2t^3}{3}}.
$$

代入 $t=0$ 得 $u=e^x$、$u_t=x^2$。再计算 $u_{tt}=a^2e^x\cosh(at)+2a^2t=a^2u_{xx}$，方程也成立。

### 三、端点怎样改变行波

固定端要求位移始终为零。若在 $x=0$ 的左侧把初位移和初速度都作奇延拓，达朗贝尔公式中两项在 $x=0$ 分别为零。反射波因此发生反相。自由端要求 $u_x(0,t)=0$，对应偶延拓，反射时位移同相。

在 $0<x<\ell$ 上，若两个端点都固定，对两端反复作奇延拓便得到周期为 $2\ell$ 的函数。它的[傅里叶级数](01-fourier-transform.md#_2)只含 $\sin(n\pi x/\ell)$。下面从边界条件直接推导这一组空间函数。

## 第二节　边界条件与本征值

### 一、从初值问题到两点边值问题

对 $X''+\lambda X=0$，在同一点给出 $X(0)$ 和 $X'(0)$ 即可唯一确定解。若改在两端指定 $X(0)=X(\ell)=0$，零解总是存在。我们关心哪些 $\lambda$ 还允许非零解。这样的参数称为**本征值**，相应的非零解称为**本征函数**。

设 $\ell>0$。对弦而言，第一类边界条件（Dirichlet）指定位移，第二类（Neumann）指定法向导数，第三类（Robin）指定二者的线性组合。两端采用不同类型称为混合边界条件。周期条件则把两端的函数值和导数分别联系起来。

### 二、两端固定时的本征值

考虑

$$
-X''=\lambda X,\qquad X(0)=X(\ell)=0.
$$

两边乘 $\overline X$ 并从 $0$ 积到 $\ell$。分部积分一次得

$$
\lambda\int_0^\ell |X|^2\,dx
=-[X'\overline X]_0^\ell+\int_0^\ell |X'|^2\,dx.
$$

边界项为零。非零解的平方积分为正，因此 $\lambda$ 是非负实数。若 $\lambda=0$，则 $X'\equiv0$，只能得到常数解，而固定端又使该常数为零。于是

$$
\lambda=\frac{\int_0^\ell |X'|^2\,dx}{\int_0^\ell |X|^2\,dx}>0.
$$

令 $k=\sqrt\lambda$。通解 $X=C_1\cos kx+C_2\sin kx$ 代入左端条件得 $C_1=0$。要有非零解，右端条件要求 $\sin k\ell=0$。略去任意非零常数倍，取

$$
\boxed{k_n=\frac{n\pi}{\ell},\qquad\lambda_n=k_n^2,\qquad
X_n(x)=\sin\frac{n\pi x}{\ell}},\qquad n=1,2,\ldots
$$

### 三、一端固定、一端自由

保留 $X(0)=0$，改令 $X'(\ell)=0$。分部积分中的边界项仍为零，常数解仍被左端排除。对 $k>0$ 有 $X=C\sin kx$，故

$$
X'(\ell)=Ck\cos k\ell=0
\quad\Longrightarrow\quad
k\ell=\left(n-\frac12\right)\pi,\qquad n=1,2,\ldots
$$

于是本征值为 $\lambda_n=[(n-\tfrac12)\pi/\ell]^2$，本征函数为 $\sin[(n-\tfrac12)\pi x/\ell]$。第一振型从固定端的波节到自由端的波腹，只占四分之一波长。交换两端的条件，波数不变，本征函数改为余弦。

![两端固定及一端自由的振型](assets/modes.png)

图 3.2　两类边界下的前三个振型。实心点表示固定端，空心点表示自由端，短横线表示端点处切线水平。

### 四、常用边界条件下的谱

下表列出 $-X''=\lambda X$ 在 $[0,\ell]$ 上的非零解，$\lambda=k^2$。记 $\kappa_n=n\pi/\ell$、$\nu_n=(n-\tfrac12)\pi/\ell$，表内 $n=1,2,\ldots$。

| 齐次边界条件 | 正波数 $k$ | 正本征值对应的函数 | 零本征值对应的函数 |
| :--- | :--- | :--- | :--- |
| $X(0)=X(\ell)=0$ | $\kappa_n$ | $\sin\kappa_n x$ | 无 |
| $X'(0)=X'(\ell)=0$ | $\kappa_n$ | $\cos\kappa_n x$ | $1$ |
| $X(0)=X'(\ell)=0$ | $\nu_n$ | $\sin\nu_n x$ | 无 |
| $X'(0)=X(\ell)=0$ | $\nu_n$ | $\cos\nu_n x$ | 无 |
| 两端周期相接 | $2\kappa_n$ | $\cos 2\kappa_n x,\ \sin 2\kappa_n x$ | $1$ |

**两端自由。** 对 $k>0$，$X'(0)=0$ 消去正弦项，$X'(\ell)=0$ 给出 $\sin k\ell=0$。对 $\lambda=0$，$X=C_1+C_2x$ 中的常数项可以保留。这一振型表示整根弦作相同的平移。

**周期边界。** 要求 $X(0)=X(\ell)$、$X'(0)=X'(\ell)$。对 $k>0$，将通解代入，系数行列式为 $2(1-\cos k\ell)$（导数方程已除以 $k$）。非零解要求 $k\ell=2n\pi$，这时正弦、余弦都满足条件。区间长为 $2\pi$ 时，正本征值恰为 $n^2$，每一个都对应两个线性无关的本征函数。

**弹性端点。** 例如 $X(0)=0$、$X'(\ell)+hX(\ell)=0$，其中 $h\ge0$。分部积分右端变为 $\int_0^\ell |X'|^2\,dx+h|X(\ell)|^2$，故仍有 $\lambda>0$。允许的正波数满足

$$
k\cos k\ell+h\sin k\ell=0.
$$

当 $h=0$ 时恢复自由端。当 $h$ 增大时，端点位移受到更强的约束。一般 Robin 条件需结合边界项判断本征值的符号。

## 第三节　本征函数展开与非齐次边值问题

### 一、为什么能逐项确定系数

设 $X_m,X_n$ 是同一组齐次边界条件下的两个实本征函数。将两方程交叉相乘后相减，积分得

$$
(\lambda_n-\lambda_m)\int_0^\ell X_mX_n\,dx
=[X_m'X_n-X_mX_n']_0^\ell.
$$

对于齐次分离边界条件，方括号在每个端点都为零。对于周期条件，两个端点的值相同，作差仍为零。因此不同本征值对应的本征函数彼此正交。周期情形下，同一本征值对应的正弦与余弦可直接积分验证正交性。

以两端固定为例，利用 $\sin^2\theta=(1-\cos 2\theta)/2$ 可得

$$
\int_0^\ell \sin\frac{m\pi x}{\ell}\sin\frac{n\pi x}{\ell}\,dx
=\frac{\ell}{2}\delta_{mn}.
$$

这里 $\delta_{mn}$ 在 $m=n$ 时为 $1$，否则为 $0$。正交性使系数能够单独算出，完备性保证能用这些函数表示任意平方可积的初始分布。对固定端，完备性可由奇延拓后的傅里叶级数得到。于是

$$
g(x)=\sum_{n=1}^\infty g_nX_n(x),\qquad
g_n=\frac{\int_0^\ell g(x)X_n(x)\,dx}{\int_0^\ell X_n^2(x)\,dx}
=\frac2\ell\int_0^\ell g(x)\sin\frac{n\pi x}{\ell}\,dx.
$$

等号一般在均方意义下成立。对分段光滑函数，内点处的级数收敛到左右极限的平均值。

### 二、混合边界下怎样展开函数

对左端固定、右端自由的情形，先把 $g$ 关于 $x=\ell$ 偶延拓至 $[0,2\ell]$，再作正弦展开。第 $j$ 项的系数中，后半段令 $s=2\ell-x$，利用

$$
\sin\frac{j\pi(2\ell-s)}{2\ell}=(-1)^{j+1}\sin\frac{j\pi s}{2\ell}
$$

可知偶数项抵消，奇数项加倍。令 $j=2n-1$，恰好得到

$$
\boxed{g(x)=\sum_{n=1}^\infty g_n\sin\nu_n x,\qquad
g_n=\frac2\ell\int_0^\ell g(x)\sin\nu_n x\,dx},\qquad
\nu_n=\frac{(n-\tfrac12)\pi}{\ell}.
$$

因此在这一边界条件下，单用半整数波数的正弦系就已经完备。

### 三、非齐次问题的可解性

给定一个实参数 $\mu$，考虑

$$
y''+\mu^2y=f(x),\qquad y(0)=0,\quad y'(\ell)=0.
$$

取 $X_n=\sin\nu_n x$、$\lambda_n=\nu_n^2$。把 $y,f$ 分别展开为 $\sum c_nX_n$、$\sum f_nX_n$。将原方程乘 $X_n$ 后分部积分两次，边界项 $[y'X_n-yX_n']_0^\ell$ 消失，于是

$$
\int_0^\ell y''X_n\,dx=-\lambda_n\int_0^\ell yX_n\,dx
\quad\Longrightarrow\quad
\boxed{(\mu^2-\lambda_n)c_n=f_n}.
$$

这里 $\mu$ 由方程给定，$\lambda_n$ 由边界条件选出。所有分量都用同一个 $\mu$。

**若 $\mu^2$ 不等于任何本征值**，所有系数唯一确定。在 $f$ 连续时，解可表示为

$$
y(x)=\sum_{n=1}^\infty\frac{f_n}{\mu^2-\lambda_n}\sin\nu_n x.
$$

**若 $\mu^2=\lambda_j$**，第 $j$ 个方程变为 $0\cdot c_j=f_j$。当 $f_j\ne0$ 时无解。当 $f_j=0$ 时其余系数仍被确定，$c_j$ 任意，两个解之差是 $X_j$ 的常数倍。

这一结论也可直接由初值解验证。取 $\mu=\nu_j>0$，满足左端条件的通解为

$$
y(x)=C\sin\nu_jx+\frac1{\nu_j}\int_0^x\sin[\nu_j(x-t)]f(t)\,dt.
$$

对 $x$ 求导后令 $x=\ell$，由于 $\cos\nu_j\ell=0$，有

$$
y'(\ell)=(-1)^{j-1}\int_0^\ell f(t)\sin\nu_j t\,dt.
$$

右端为零恰好等价于 $f_j=0$，且与 $C$ 的取值无关。[第二章的周期解问题](02-ordinary-differential-equations.md#_15)遵循相同规律。周期本征值 $n^2$ 有两个独立振型，所以需要同时满足两个正交条件。

### 例 2　外力分量怎样决定解的存在性

取 $\ell=\pi$，左端固定、右端自由，令 $\mu^2=1/4$。前两个本征函数是 $\sin(x/2)$ 和 $\sin(3x/2)$。

若 $f=\sin(x/2)$，则 $f_1=1$，边值问题无解。若 $f=\sin(3x/2)$，则 $f_1=0$，而 $c_2=1/(1/4-9/4)=-1/2$，所以

$$
y(x)=C\sin\frac x2-\frac12\sin\frac{3x}{2}.
$$

任意 $C$ 都满足两端条件。若再指定 $y'(0)$，由 $y'(0)=C/2-3/4$ 即可求出 $C$。

### 四、用什么条件确定唯一性

任意两个解之差满足齐次方程及相应的齐次边界条件。若齐次问题只有零解，则非齐次问题一旦有解就必唯一。若齐次问题有非零解，给特解加上任意齐次解仍满足全部条件。

例如在 $[0,\ell]$ 上，$y''=f$、$y'(0)=\alpha$、$y'(\ell)=\beta$ 经一次积分就给出条件 $\int_0^\ell f(x)\,dx=\beta-\alpha$。满足时可由积分构造解，且只差一个任意常数。这正是零本征值所对应的自由度。

## 第四节　两端固定弦的自由振动

### 一、分离空间和时间

设长为 $\ell$ 的均匀弦两端固定，波速为 $a$。定解问题为

$$
\begin{cases}
u_{tt}-a^2u_{xx}=0,&0<x<\ell,\quad t>0,\\
u(0,t)=u(\ell,t)=0,&t\ge0,\\
u(x,0)=\varphi(x),\quad u_t(x,0)=\psi(x),&0<x<\ell.
\end{cases}
$$

先只考虑方程和边界条件，寻找非零的乘积解 $u(x,t)=X(x)T(t)$。代入得 $XT''=a^2X''T$。在 $XT\ne0$ 处，

$$
\frac{X''(x)}{X(x)}=\frac{T''(t)}{a^2T(t)}=-\lambda.
$$

左边只随 $x$ 变化，右边只随 $t$ 变化，二者对独立的 $x,t$ 恒等，因而只能是常数。固定任一使 $T(t_0)\ne0$ 的时刻代回乘积方程，可知空间方程在 $X$ 的零点也成立。时间方程同理。由此得到

$$
\begin{cases}
X''+\lambda X=0,\\
X(0)=X(\ell)=0,
\end{cases}
\qquad T''+a^2\lambda T=0.
$$

空间问题已经解出。对每个 $n=1,2,\ldots$，

$$
k_n=\frac{n\pi}{\ell},\qquad
\lambda_n=k_n^2,\qquad \omega_n=a\sqrt{\lambda_n}=\frac{n\pi a}{\ell}.
$$

其中 $k_n$ 为波数，$\lambda_n$ 是空间算子 $-d^2/dx^2$ 的本征值，$\omega_n$ 是角频率。它们的量纲分别为长度的负一次方、长度的负二次方和时间的负一次方。

### 二、驻波及其叠加

解 $T_n''+\omega_n^2T_n=0$，把空间因子的常数并入时间系数，便得到一列驻波

$$
u_n(x,t)=\left(A_n\cos\omega_nt+B_n\sin\omega_nt\right)\sin k_nx.
$$

第 $n$ 个振型的波节位于 $x=j\ell/n$，$j=0,1,\ldots,n$。相邻两波节间是半个波长，因而波长为 $2\ell/n$，普通频率为 $\omega_n/(2\pi)=na/(2\ell)$。

一个乘积解要求初位移和初速度都与同一个 $X_n$ 成比例。一般的初始条件做不到这一点。利用方程和齐次边界条件的线性，把所有振型叠加，

$$
\boxed{u(x,t)=\sum_{n=1}^\infty
\left(A_n\cos\frac{n\pi at}{\ell}+B_n\sin\frac{n\pi at}{\ell}\right)
\sin\frac{n\pi x}{\ell}}.
$$

### 三、由初始条件确定两组系数

对级数令 $t=0$，再对时间求导后令 $t=0$，分别得到

$$
\varphi(x)=\sum_{n=1}^\infty A_n\sin k_nx,\qquad
\psi(x)=\sum_{n=1}^\infty \omega_n B_n\sin k_nx.
$$

两式同乘 $\sin k_mx$，从 $0$ 积到 $\ell$。正交性消去所有 $n\ne m$ 的项，剩下的平方积分等于 $\ell/2$。从而

$$
\boxed{\begin{aligned}
A_n&=\frac2\ell\int_0^\ell \varphi(x)\sin\frac{n\pi x}{\ell}\,dx,\\[3pt]
B_n&=\frac{2}{\ell\omega_n}\int_0^\ell\psi(x)\sin\frac{n\pi x}{\ell}\,dx
=\frac{2}{n\pi a}\int_0^\ell\psi(x)\sin\frac{n\pi x}{\ell}\,dx.
\end{aligned}}
$$

初速度的正弦系数是 $\omega_nB_n$。出现 $\omega_n$ 是因为 $\sin\omega_nt$ 在零时刻的导数为 $\omega_n$。从量纲也可看出，速度除以角频率才与位移具有相同量纲。

### 例 3　初位移和初速度激发不同振型

令 $\varphi(x)=h\sin(\pi x/\ell)$，$\psi(x)=v\sin(2\pi x/\ell)$。由正交性，只有 $A_1=h$ 和 $B_2=v/\omega_2$ 可能非零。解为

$$
u(x,t)=h\cos\frac{\pi at}{\ell}\sin\frac{\pi x}{\ell}
+\frac{v\ell}{2\pi a}\sin\frac{2\pi at}{\ell}\sin\frac{2\pi x}{\ell}.
$$

第一项决定初始形状，第二项在零时刻位移为零，求导后恰给出指定初速度。在弦的中点 $x=\ell/2$，第二振型恒为零。因此只观察中点，无法判断第二振型是否受到激发。

### 例 4　从中点拨弦后静止释放

将弦的中点向上拉高 $h$，使两侧各为一条直线，然后松手。此时 $\psi=0$，故所有 $B_n=0$，而

$$
\varphi(x)=\frac{2h}{\ell}\begin{cases}x,&0\le x\le\ell/2,\\
\ell-x,&\ell/2<x\le\ell.\end{cases}
$$

后半段作代换 $s=\ell-x$，由 $\sin[k_n(\ell-s)]=(-1)^{n+1}\sin k_ns$，得到

$$
\begin{aligned}
A_n&=\frac{4h}{\ell^2}\bigl[1-(-1)^n\bigr]\int_0^{\ell/2}x\sin k_nx\,dx\\
&=\frac{4h}{\ell^2}\bigl[1-(-1)^n\bigr]
\left[-\frac{\ell}{2k_n}\cos\frac{n\pi}2+\frac1{k_n^2}\sin\frac{n\pi}2\right]\\
&=\frac{8h}{n^2\pi^2}\sin\frac{n\pi}2.
\end{aligned}
$$

偶数阶振型关于中点反对称，与初位移正交，因而只有奇次谐波出现。写出位移为

$$
u(x,t)=\frac{8h}{\pi^2}\sum_{j=0}^\infty
\frac{(-1)^j}{(2j+1)^2}
\cos\frac{(2j+1)\pi at}{\ell}\sin\frac{(2j+1)\pi x}{\ell}.
$$

![拨弦的四个时刻](assets/pluck.png)

图 3.3　以基频周期 $T=2\ell/a$ 计时。在 $T/4$ 时所有奇次谐波的位移同时为零，弦通过平衡位置。在 $T/2$ 时，弦的形状恰好上下翻转。

### 四、级数解的意义与唯一性

**何时可以逐项求导。** 若 $\sum_{n\ge1}n^2(|A_n|+|B_n|)<\infty$，各二阶导数级数一致收敛，因而可逐项代入方程。要使初始条件与固定端在角点相容，连续的位移和速度还应满足

$$
\varphi(0)=\varphi(\ell)=0,\qquad \psi(0)=\psi(\ell)=0.
$$

若要求二阶导数连续到角点且方程在那里成立，还需 $\varphi''(0)=\varphi''(\ell)=0$。拨弦例中的初位移在中点有折角，位移级数仍一致收敛。沿折角传播的特征线，导数可能跳跃，此时可在分段光滑区域内验证方程，整体按能量解理解。

**能量法证明唯一性。** 设 $u_1,u_2$ 是同一问题的两个经典解。其差 $w=u_1-u_2$ 满足齐次方程、固定端条件和零初值。定义

$$
E(t)=\frac12\int_0^\ell\bigl(w_t^2+a^2w_x^2\bigr)\,dx.
$$

按时间求导，对含 $w_{xt}$ 的一项分部积分，得

$$
E'(t)=\int_0^\ell w_t(w_{tt}-a^2w_{xx})\,dx+a^2[w_tw_x]_0^\ell=0.
$$

积分因波动方程为零，边界项因固定端速度恒为零而消失。由 $E(0)=0$，知 $w_t=w_x=0$，再由零初值知 $w\equiv0$。因此当奇延拓得到的行波解与分离变量得到的驻波解均为经典解时，它们必定相同。

### 五、行波和驻波的联系

用单个正弦振型直接比较两种方法。取 $\varphi(x)=\sin k_nx$、$\psi=0$。它的奇延拓仍为同一个正弦函数。达朗贝尔公式给出

$$
\frac{\sin[k_n(x+at)]+\sin[k_n(x-at)]}{2}
=\sin k_nx\cos\omega_nt.
$$

两个振幅相等、传播方向相反的行波叠加，恰好形成分离变量法中的一个驻波。允许的波数由两端条件选定，初位移和初速度再决定各驻波的振幅和相位。
