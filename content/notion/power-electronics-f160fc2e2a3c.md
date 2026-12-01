# 三相坐标变换｜Clarke、Park 与 Simulink

> 专栏：电力电子 · Notion 最后编辑：2026-11-22T13:01:00.000Z
>
> 来源：https://www.notion.so/4209d738588381d8ba10f160fc2e2a3c

根据木修于淋的 B 站专栏整理。原文发表于 2021 年 7 月 1 日，页面显示最后编辑于 2025 年 8 月 25 日。 [B 站原文](<https://www.bilibili.com/opus/542384859742652878>) · [配套视频](<https://www.bilibili.com/video/BV1dX4y1A7YF/>)

### 1. 从三相波形到旋转坐标

**Clarke 把三相量写成静止平面上的两个正交分量和一个零轴分量。Park 再把平面上的矢量投影到同步旋转的 **$d$**、**$q$** 轴。**

$$
abc \;\xrightarrow{\mathrm{Clarke}}\; \alpha\beta0
\;\xrightarrow{\mathrm{Park}}\; dq0
$$

以 $A$ 轴为角度零点，逆时针为正。令 $\theta=\omega t$，正序三相余弦为 $x_a=X_m\cos\theta$、$x_b=X_m\cos(\theta-2\pi/3)$、$x_c=X_m\cos(\theta+2\pi/3)$。经过等幅值 Clarke 变换，$x_\alpha=X_m\cos\theta$，$x_\beta=X_m\sin\theta$。两条波形在时间上相差 $90^\circ$，合在一起是幅值为 $X_m$、以角速度 $\omega$ 逆时针旋转的矢量。若 $d$ 轴跟着它同步旋转，稳态下就有 $x_d=X_m$、$x_q=0$，因此可以用 PI 调节同步坐标系中的直流给定。

三相的**空间轴位置**和三相波形的**时间相位**分别记。这里空间上 B 轴在 A 轴逆时针 $120^\circ$，而时间上 B 相正序波形比 A 相晚 $120^\circ$。把空间轴与各相瞬时值对应起来，便能判断合成矢量向哪边转。 [三相空间矢量原图](<https://i0.hdslb.com/bfs/article/4ca1bcc7f07ed96d0e2f587bba16587d1418f798.png>) · [SVPWM 配套视频](<https://www.bilibili.com/video/BV1o3411b7j7>)

### 2. Clarke 变换与反变换

#### 2.1 α 轴与 A 轴重合

![三相轴与静止 αβ 轴的相对位置。图源：木修于淋，B 站原文。](assets/power-electronics-f160fc2e2a3c-4209d7385883810f9d95d01c60885e93.png)

三相轴与静止 αβ 轴的相对位置。图源：木修于淋，B 站原文。

三相轴的空间方向分别取 $0$、$2\pi/3$、$-2\pi/3$。把各相瞬时值乘上各自的轴方向再求和，得到复平面上的矢量。平衡正序输入时，未归一化的合成矢量幅值为 $3X_m/2$，所以等幅值变换在平面分量上乘 $2/3$。

$$
x_\alpha+\mathrm j x_\beta
=\frac{2}{3}\left(x_a+x_b e^{\mathrm j2\pi/3}+x_c e^{-\mathrm j2\pi/3}\right)
$$

当 $\alpha$ 轴与 $A$ 轴重合、$\beta$ 轴超前 $\alpha$ 轴 $90^\circ$ 时，等幅值正、反变换为

$$
\begin{bmatrix}x_\alpha\\x_\beta\\x_0\end{bmatrix}
=C_\mathrm A\begin{bmatrix}x_a\\x_b\\x_c\end{bmatrix},
\qquad
C_\mathrm A=\frac23\begin{bmatrix}
1&-\frac12&-\frac12\\
0&\frac{\sqrt3}{2}&-\frac{\sqrt3}{2}\\
\frac12&\frac12&\frac12
\end{bmatrix}
$$

$$
C_\mathrm A^{-1}=\begin{bmatrix}
1&0&1\\
-\frac12&\frac{\sqrt3}{2}&1\\
-\frac12&-\frac{\sqrt3}{2}&1
\end{bmatrix}
$$

$x_0=(x_a+x_b+x_c)/3$ 表示三相共有的分量。平衡三相的 $x_0=0$，此时 $x_\alpha=x_a$。有负序时，$x_0$ 仍可能为零，负序会在 $\alpha\beta$ 平面反向旋转。若教材把 $\alpha'$ 轴放在 $A$ 轴后方 $90^\circ$，则 $\beta'$ 轴与 $A$ 轴重合，分量改写为 $(x_{\alpha'},x_{\beta'},x_0)=(-x_\beta,x_\alpha,x_0)$。比较两套公式时，先画轴方向。

由 $e^{\mathrm j\psi}=\cos\psi+\mathrm j\sin\psi$ 分别取合成矢量的实部与虚部，直接得到以下两行。代入平衡余弦三相量，就能从波形上复核增益和相位。

$$
\begin{aligned}
x_\alpha&=\frac23\left(x_a-\frac{x_b+x_c}{2}\right)=X_m\cos\theta,\\
x_\beta&=\frac{x_b-x_c}{\sqrt3}=X_m\sin\theta.
\end{aligned}
$$

原文的仿真给三相各设单位峰值，把转换前后同时接入 Scope。$\alpha$ 和 $\beta$ 峰值均为 1，$\alpha$ 比 $\beta$ 早四分之一个周期。以 50 Hz 为例，$t=0$ 时 $(x_\alpha,x_\beta)=(1,0)$，$t=5\,\mathrm{ms}$ 时为 $(0,1)$。 [原文模型](<https://i0.hdslb.com/bfs/article/a0799cb8267f216e7ee60213a17154a1c2b22d44.png>) · [信号源设置](<https://i0.hdslb.com/bfs/article/3dbf96d1a5b27bc24d19634f49ced0ecad862395.png>)

![Clarke 变换的输出波形，供对照幅值与相位。图源：木修于淋，B 站原文。](assets/power-electronics-f160fc2e2a3c-4209d7385883817894dbe5599a4ae3c7.png)

Clarke 变换的输出波形，供对照幅值与相位。图源：木修于淋，B 站原文。

#### 2.2 用三相和提取零序

同频的三相不平衡正弦量可分成正序、负序和零序三组。正序与负序各自三相相加为零。零序在 A、B、C 三相上同相且相等，于是三相瞬时值之和正好是零序瞬时值的三倍。三相三线制的线电流满足 $i_a+i_b+i_c=0$。分析含中性线的系统时，保留 $i_0$ 及对应的功率项。 [三相不平衡信号配套视频](<https://www.bilibili.com/video/BV1Nh411p7wx>)

#### 2.3 α 轴落后 A 轴 90° 的约定

![另一种 Clarke 轴约定，β′ 与 A 轴重合。图源：木修于淋，B 站原文。](assets/power-electronics-f160fc2e2a3c-4209d738588381eb9e73cfc7f981400a.png)

另一种 Clarke 轴约定，β′ 与 A 轴重合。图源：木修于淋，B 站原文。

把常用矩阵的第二行变号放到第一行，原第一行放到第二行，零轴行保持原样，得到

$$
C_\mathrm A'
=\frac23\begin{bmatrix}
0&-\frac{\sqrt3}{2}&\frac{\sqrt3}{2}\\
1&-\frac12&-\frac12\\
\frac12&\frac12&\frac12
\end{bmatrix}.
$$

对于同一组余弦输入，$(x_{\alpha'},x_{\beta'})=X_m(-\sin\theta,\cos\theta)$，两者仍相差 $90^\circ$，与 A 相同相的量现在在 $\beta'$ 轴上。做逆变换时先用 $x_\alpha=x_{\beta'}$、$x_\beta=-x_{\alpha'}$ 恢复原轴约定，再应用 $C_\mathrm A^{-1}$。 [原文仿真模型](<https://i0.hdslb.com/bfs/article/4b8b3a8f3259a73066a752f7ba063840c352c771.png>) · [原文波形](<https://i0.hdslb.com/bfs/article/5f51b738a69b404ecc0ae7302328cf6b7aefd127.png>)

### 3. 等幅值与等功率

等功率变换把 Clarke 矩阵的三行分别归一化，得到正交矩阵 $C_\mathrm P$，因此 $C_\mathrm P^{-1}=C_\mathrm P^\mathsf T$。

$$
C_\mathrm P=
\operatorname{diag}\!\left(\sqrt{\frac32},\sqrt{\frac32},\sqrt3\right) C_\mathrm A
=\sqrt{\frac23}\begin{bmatrix}
1&-\frac12&-\frac12\\
0&\frac{\sqrt3}{2}&-\frac{\sqrt3}{2}\\
\frac{1}{\sqrt2}&\frac{1}{\sqrt2}&\frac{1}{\sqrt2}
\end{bmatrix}
$$

用相同的变换处理电压和电流。Park 只在 $dq$ 平面内做正交旋转，因此不改变平面内积。以下两个式子都能算出原三相瞬时有功功率 $p=u_ai_a+u_bi_b+u_ci_c$。

- **等幅值坐标**　$p=\tfrac32(u_di_d+u_qi_q)+3u_0i_0$。零轴功率为零时，只需保留 $3/2$ 项。

- **等功率坐标**　$p=u_di_d+u_qi_q+u_0i_0$。

电压、电流的标度因子会成对相乘，因此平面缩放 $\sqrt{3/2}$ 对应功率系数 $3/2$，零轴缩放 $\sqrt3$ 对应功率系数 $3$。在反变换中，把等幅值逆矩阵的三列分别乘以 $\sqrt{2/3}$、$\sqrt{2/3}$、$1/\sqrt3$，即可由等功率坐标反求三相。 [MathWorks · Clarke Transform](<https://www.mathworks.com/help/simscape-electrical/ref/clarketransform.md>)

#### 用平衡正弦的平均功率求等功率系数

设相电压和相电流峰值分别为 $U_m$、$I_m$，电压超前电流 $\delta$。用有效值计算三相平均有功功率，得到 $P_{abc}=3U_m I_m\cos\delta/2$。如果把未经缩放的三相合成矢量再乘 $k$，两根正交轴上电压、电流峰值分别为 $3kU_m/2$ 和 $3kI_m/2$。两轴平均功率相加得到

$$
P_{\alpha\beta}=2\cdot\frac{(3kU_m/2)(3kI_m/2)}{2}\cos\delta
=\frac{9k^2}{4}U_mI_m\cos\delta.
$$

令两个表达式对任意 $\delta$ 相等，得 $k=\sqrt{2/3}$。给零轴选单位行向量 $(1,1,1)/\sqrt3$，就能把同样的功率一致性推广到含零序的瞬时量。 [原文引用的等功率推导图](<https://i0.hdslb.com/bfs/article/a8573a403cea8210675d73a0c08af43dbc461546.png>)

### 4. Park 变换与起始轴对齐

设 $\phi$ 是从 $\alpha$ 轴到实际 $d$ 轴的角度，且 $q$ 轴超前 $d$ 轴 $90^\circ$。正变换是将矢量投影到这两根轴上。

$$
\begin{bmatrix}x_d\\x_q\\x_0\end{bmatrix}
=R(\phi)\begin{bmatrix}x_\alpha\\x_\beta\\x_0\end{bmatrix},
\qquad
R(\phi)=\begin{bmatrix}
\cos\phi&\sin\phi&0\\
-\sin\phi&\cos\phi&0\\
0&0&1
\end{bmatrix}
$$

组合变换为 $R(\phi)C$，逆变换为 $C^{-1}R(-\phi)$，其中 $C$ 取同一归一化约定下的 Clarke 矩阵。若矢量的实际空间角为 $\gamma$，就有 $x_d=X\cos(\gamma-\phi)$、$x_q=X\sin(\gamma-\phi)$。当 $d$ 轴对准矢量时，$x_q=0$，$x_d$ 等于所用坐标标度下的矢量幅值。

下表用平衡正序、单位峰值、等幅值变换，且 $\theta$ 为 A 相波形的正弦或余弦自变量。表中每格为 $(x_d,x_q)$。

<table>
<tr><th>A 相输入</th><th>A 相轴与 d 轴起始对齐，$\phi=\theta$</th><th>A 相轴与 q 轴起始对齐，$\phi=\theta-\pi/2$</th></tr>
<tr><td>$\cos\theta$</td><td>$(1,0)$</td><td>$(0,1)$</td></tr>
<tr><td>$\sin\theta$</td><td>$(0,-1)$</td><td>$(1,0)$</td></tr>
</table>

三相正弦输入经 Clarke 后是 $(\sin\theta,-\cos\theta)$，它在平面上的空间角是 $\theta-\pi/2$。因此，当角度端口仍喂入同一个 $\theta$ 时，选 q 轴起始对齐，就能让实际 $d$ 轴对准正弦输入的矢量。 [MathWorks · Park Transform](<https://www.mathworks.com/help/simscape-electrical/ref/parktransform.md>)

#### 两种对齐方式的直接变换

![d 轴从 A 轴起始，与余弦型空间矢量对齐。图源：木修于淋，B 站原文。](assets/power-electronics-f160fc2e2a3c-4209d7385883816d8298e023d4e002a6.png)

d 轴从 A 轴起始，与余弦型空间矢量对齐。图源：木修于淋，B 站原文。

![d 轴起始落后 A 轴 90°，q 轴从 A 轴起始。图源：木修于淋，B 站原文。](assets/power-electronics-f160fc2e2a3c-4209d73858838131a6eecf52f0390246.png)

d 轴起始落后 A 轴 90°，q 轴从 A 轴起始。图源：木修于淋，B 站原文。

令 $\theta_a=\theta$、$\theta_b=\theta-2\pi/3$、$\theta_c=\theta+2\pi/3$，并记 $c_k=\cos\theta_k$、$s_k=\sin\theta_k$。将 Clarke 和 Park 的矩阵相乘，在等幅值标度下可直接由三相算到 $dq0$。

$$
\begin{aligned}
T_{\mathrm{d}}&=\frac23\begin{bmatrix}
c_a&c_b&c_c\\
-s_a&-s_b&-s_c\\
\frac12&\frac12&\frac12
\end{bmatrix},&
T_{\mathrm{q}}&=\frac23\begin{bmatrix}
s_a&s_b&s_c\\
c_a&c_b&c_c\\
\frac12&\frac12&\frac12
\end{bmatrix}.
\end{aligned}
$$

逐相反算时，d 轴起始对齐用 $x_k=c_kx_d-s_kx_q+x_0$，q 轴起始对齐用 $x_k=s_kx_d+c_kx_q+x_0$，其中 $k\in\{a,b,c\}$。如果改变角度零点，正、反变换和锁相环都要采用相同约定。只要矢量与坐标系同速，$dq$ 可以是任意一对常数。哪一轴为零由相对角度决定。

### 5. Simulink 核对步骤

1. 生成幅值为 1、频率为 50 Hz 的平衡正序三相量。三相自变量统一用 $\theta$、$\theta-2\pi/3$、$\theta+2\pi/3$，给 Park 角度端口的 $\theta=2\pi\cdot50t$ 用弧度。

2. 先关闭 ` Power Invariant `。若使用 Simscape Electrical 的 ` Park Transform `，可直接接入 $abc$，用 ` Phase-a axis alignment ` 的 ` D-axis ` 或 ` Q-axis ` 对照上表。原文旧模块的两种设置分别是起始与 A 轴重合、起始滞后 A 轴 $90^\circ$。若采用两级实现，就先看 $\alpha\beta$ 波形，再用上节的 $R(\phi)$ 得到 $dq$。

3. 在 Scope 上核对四种组合的 $d$、$q$ 值及 $x_0=0$。若输出是稳定地落到另一根轴，先核对角度零点和轴对齐。若 $dq$ 周期性振荡，先核对 B、C 相序和旋转方向，再检查角频率是否同步。

4. 使用匹配的逆变换回到 $abc$，核对三相波形。若还要验证功率，加入一组三相和非零的测试数据，把 $abc$ 功率与第 3 节公式逐点比较。正、反变换、PLL 与功率计算应使用一致的轴方向和缩放约定。

本笔记对 361 个角度做了数值代入，核对四组 $dq$ 结果、含零轴量的往返变换和两种归一化的功率等式。上面的 Simulink 步骤供复做，未运行模型。

### 6. 原文图表索引

图均来自木修于淋的 B 站专栏。可从下方直接打开公式图、模型和波形。 [B 站原文](<https://www.bilibili.com/opus/542384859742652878>)

#### Clarke 约定与波形

- 常用轴约定　[空间合成矢量](<https://i0.hdslb.com/bfs/article/4ca1bcc7f07ed96d0e2f587bba16587d1418f798.png>) · [坐标轴](<https://i0.hdslb.com/bfs/article/95c1fc95fc98fef9b9ce6f82c6fce17e1d5cdcfd.png>) · [仿真模型](<https://i0.hdslb.com/bfs/article/a0799cb8267f216e7ee60213a17154a1c2b22d44.png>) · [电压设置](<https://i0.hdslb.com/bfs/article/3dbf96d1a5b27bc24d19634f49ced0ecad862395.png>) · [输出波形](<https://i0.hdslb.com/bfs/article/ad1dfd1a1e70a21ff86b8b8011c79d253a2f13a7.png>)

- 旋转 90° 的静止轴约定　[坐标轴](<https://i0.hdslb.com/bfs/article/a09b526be0b3187b3af63f8c7fc643c45482f0e7.png>) · [仿真模型](<https://i0.hdslb.com/bfs/article/4b8b3a8f3259a73066a752f7ba063840c352c771.png>) · [输出波形](<https://i0.hdslb.com/bfs/article/5f51b738a69b404ecc0ae7302328cf6b7aefd127.png>)

- 正序输入、空间矢量和等幅值矩阵　[式 1](<https://i0.hdslb.com/bfs/new_dyn/698a5ea4739912b33933a2720dc0c1fd446167138.png>) · [式 2](<https://i0.hdslb.com/bfs/article/9dac9135c3118361247ae542a4423370446167138.png>) · [式 3](<https://i0.hdslb.com/bfs/article/bf26f19f25455cd5f3ed1f86971e2071446167138.png>) · [式 4](<https://i0.hdslb.com/bfs/article/981ec31623e2be54a953c9103be0544852654afa.png>) · [式 5](<https://i0.hdslb.com/bfs/article/4c8e30ad22d1cbcc8bebac6fbc9be92f281f65c0.png>) · [式 6](<https://i0.hdslb.com/bfs/article/261b64b300b4af2ec37acd6bac79ed79ef9b578e.png>) · [式 7](<https://i0.hdslb.com/bfs/article/34775406567f96ac4a9cb2ff1ea82a7c3ebabeec.png>) · [式 8](<https://i0.hdslb.com/bfs/article/951e3d343311c6e598978617d598d036c05b689a.png>) · [式 9](<https://i0.hdslb.com/bfs/article/86024198c61037d5518deafb879929d39705a49e.png>) · [式 10](<https://i0.hdslb.com/bfs/article/5c4d60aa41858c954b26ad667ec7a9654b9e65fd.png>) · [式 11](<https://i0.hdslb.com/bfs/article/181d2a53db17848a2b93698f5edfad98ef3e6da1.png>) · [式 12](<https://i0.hdslb.com/bfs/article/b8e959087aaaafde8e10d073e909087734ee56b7.png>)

- 对称分量与零序　[式 13](<https://i0.hdslb.com/bfs/article/e557c1653ae443d35e415cb23825aec0446167138.png>) · [式 14](<https://i0.hdslb.com/bfs/article/3bd8a41175cdbec44e843353058129cd446167138.png>) · [式 15](<https://i0.hdslb.com/bfs/article/2fe4f0c0f500c80a89c535d51b70b46e446167138.png>) · [式 16](<https://i0.hdslb.com/bfs/article/43be67bd694b6f734bb792b7546ebba9446167138.png>)

- 另一种静止轴约定　[式 17](<https://i0.hdslb.com/bfs/article/242f55e0f4b8946f6f090b85d843192b1ac4319a.png>) · [式 18](<https://i0.hdslb.com/bfs/article/0809094a52c3b91ff285dfb502c86c66a7109b80.png>) · [式 19](<https://i0.hdslb.com/bfs/article/c44bc0cccbc7d9e85dc74dc263be5f6b4f93a450.png>)

#### 等功率推导

- 平均功率与矩阵　[式 20](<https://i0.hdslb.com/bfs/article/0fb4d2bddd87245626ac3c0c1282860855ba11d7.png>) · [式 21](<https://i0.hdslb.com/bfs/article/f9f56185d4aa10f48d0508991497065b80d84f15.png>) · [式 22](<https://i0.hdslb.com/bfs/article/2b6cc8907ea6b3f61dc018d466a4fd60b8a2c413.png>) · [式 23](<https://i0.hdslb.com/bfs/article/4e3a48db55018f9efac6b4175a433f4730eb4202.png>) · [式 24](<https://i0.hdslb.com/bfs/article/238880c75535305d075fd2a6838f23d3ca5ffa0e.png>) · [式 25](<https://i0.hdslb.com/bfs/article/56976273b60139948ea71b95c31694b3209f91c2.png>) · [式 26](<https://i0.hdslb.com/bfs/article/592d2903e253934c42d6c4d82d7cbbeb2e9fdf3c.png>) · [式 27](<https://i0.hdslb.com/bfs/article/09829e6a69d0aa047e6b399f2fd9bc2506ad3b94.png>) · [书中推导图](<https://i0.hdslb.com/bfs/article/a8573a403cea8210675d73a0c08af43dbc461546.png>)

#### Park 约定与波形

- 坐标轴与模块设置　[d 轴对齐](<https://i0.hdslb.com/bfs/article/551521087e3c50e5b7e5108507cecb968aed0148.png>) · [q 轴对齐](<https://i0.hdslb.com/bfs/article/8eed6cc29c65abd541c2f4b24a6b8f1654c90f40.png>) · [旧版模块帮助](<https://i0.hdslb.com/bfs/article/93ec1ea01d1877be59dd4b04332aa2280d929cd7.png>)

- 输出波形　[余弦／d 轴对齐](<https://i0.hdslb.com/bfs/article/c6cdb3f66f75f510c60650222b448613446167138.png>) · [余弦／q 轴对齐](<https://i0.hdslb.com/bfs/article/62165c4feff214dfee240670f77a6419446167138.png>) · [正弦／d 轴对齐](<https://i0.hdslb.com/bfs/article/703cf8bbe851b79c76b4965a8c71ebcb446167138.png>) · [正弦／q 轴对齐](<https://i0.hdslb.com/bfs/article/9a9f1bbfe8de9b4dfb02f2a3ab31a7a0446167138.png>)

- 投影、直接变换和单位输入　[式 28](<https://i0.hdslb.com/bfs/article/48072d237d14846feac616f0344260b92f70b3f1.png>) · [式 29](<https://i0.hdslb.com/bfs/article/db54a001017d1eceed1e7fc385ed330b220deeee.png>) · [式 30](<https://i0.hdslb.com/bfs/article/a73f0b4ca390868893252cbcf54b3261594f34ca.png>) · [式 31](<https://i0.hdslb.com/bfs/article/05e40df192a016c05312022c6a4ef7e8da277831.png>) · [式 32](<https://i0.hdslb.com/bfs/article/5474bad29d0dbab2d5ae64d7feab4306730fd9e2.png>) · [式 33](<https://i0.hdslb.com/bfs/article/89f5f48f2d59dda55254dc451f95f27a76bba5be.png>) · [式 34](<https://i0.hdslb.com/bfs/new_dyn/276cec21a4d255e43f2680fd281e1366446167138.png>) · [式 35](<https://i0.hdslb.com/bfs/article/3e89fb06957ef35d4891f85cd2603be20e5c154a.png>) · [式 36](<https://i0.hdslb.com/bfs/article/0a5eefb196b60c9a484ed1e92fe33dbf9b911541.png>) · [式 37](<https://i0.hdslb.com/bfs/article/b2d4300c5fdafaef76b8208a01db0ba08146bd1d.png>)

#### 原文结尾的公式汇总

- 等幅值矩阵　[Clarke](<https://i0.hdslb.com/bfs/article/27c904d073c0c39964c7c6fce6c4e312446167138.png>) · [q 轴对齐的 Park](<https://i0.hdslb.com/bfs/article/1fae6b28f4c067c8d7503b98c05362aa446167138.png>) · [q 轴对齐的 abc 与 dq0](<https://i0.hdslb.com/bfs/article/b76ed03a2d39bc1da7339a1542f38bd0446167138.png>) · [d 轴对齐的 Park](<https://i0.hdslb.com/bfs/article/e405d4a9afc6bec31e7f88af39df0fdb446167138.png>) · [d 轴对齐的 abc 与 dq0](<https://i0.hdslb.com/bfs/article/ef6701787d85ae9d0bcdbb84fb1a30d4446167138.png>)

- Mathematica 求逆过程　[截图 1](<https://i0.hdslb.com/bfs/article/02fe6638449fb63c9631ee73d2fbb8ed446167138.png>) · [截图 2](<https://i0.hdslb.com/bfs/article/6a0194cbe963ca13325427446102b69a446167138.png>) · [截图 3](<https://i0.hdslb.com/bfs/article/b14d7ce42e2813bd24d4caa593370335446167138.png>) · [作者的 Mathematica 视频](<https://www.bilibili.com/video/BV1XP411B7Hm>)

- 手机端公式大图　[Clarke 正反变换](<https://i0.hdslb.com/bfs/article/8bcb70d74c452e6696bfb3bb69250fd2446167138.png>) · [q 轴对齐的 Park 正反变换](<https://i0.hdslb.com/bfs/article/f84e4abcef2851d1e48a7f39d414130b446167138.png>) · [q 轴对齐的 abc 与 dq0 正反变换](<https://i0.hdslb.com/bfs/article/a61189e1d4f228f32e6870f98e73b5ad446167138.png>) · [d 轴对齐的 Park 正反变换](<https://i0.hdslb.com/bfs/article/730bf2d5ef4a359906440b04e58fda48446167138.png>) · [d 轴对齐的 abc 与 dq0 正反变换](<https://i0.hdslb.com/bfs/article/31f105212d92a44d84f79b34f259efce446167138.png>)

原文列出的参考书为张兴、张崇巍的《PWM整流器及其控制》，陈国呈的《PWM模式与电力电子变换技术》，以及陈国呈翻译的《电力电子电路》。
