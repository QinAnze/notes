029[[原稿/物理化学/PDF/3-01热二律-LR.pdf]]
[[原稿/物理化学/PDF/3-02卡诺循环-LR-2.pdf]]
[[原稿/物理化学/PDF/3-03熵-LR.pdf]]
[[原稿/物理化学/PDF/3-04熵变计算-LR (2).pdf]]
[[原稿/物理化学/PDF/3-05热三律-LR.pdf]]
[[原稿/物理化学/PDF/3-06亥吉-LR.pdf]]
[[原稿/物理化学/PDF/3-07基本式-LR.pdf]]
[[原稿/物理化学/PDF/3-08克克方程.pdf]]

# 热二定律
## 自发过程
在自然条件（不需外力帮助）下能 够自动发生的过程
自发过程的逆过程是非自发的
自发过程不可自然逆转,但是可以通过外力帮助而逆转 e.g.:制冷机
$\ce{W->[无代价]Q 但是Q->[不可能无代价全部转移]W}$
## 热机
将热源的一部分热转化成功的机器
热机效率:$\eta=\frac{-W}{Q_{1}}$ [[原稿/物理化学/公式]]

## 热二定律的定义
不可能从单一热源吸热使之全 部对外作功而不产生其它变化
热不能自动从低温物体传给高温物体而不产生其它变化
# 卡诺循环
整体过程:$\ce{状态1->[恒温可逆膨胀]状态2->[绝热可逆膨胀]状态3->[绝热可逆压缩]状态4->[绝热可逆压缩]状态1}$
分过程: [[原稿/物理化学/公式]]
1. 1到2:$\Delta U_{1}=0,Q_{1}=-W_{1}=nRT_{1}\ln\frac{V_{2}}{V_{1}}$
2. 2到3:$Q=0,W_{2}=\Delta U_{2}=\int_{T_{1}}^{T_{2}}nC_{V,m}dT$
3. 3到4:$\Delta U_{3}=0,Q_{2}=-W_{3}=nRT_{2}\ln\frac{V_{4}}{V_{3}}$
4. 4到1:Q=0,$W_{4}=\Delta U_{4}=\int_{T_{2}}^{T_{1}}nC_{V,m}dT$
5. 整个循环过程:$\Delta U=0,-W=Q=Q_{1}+Q_{2}$
所以:$\eta=\frac{Q_{1}+Q_{2}}{Q_{1}} 又 \because \begin{cases} T_{1}V_{1}^{\eta-1}=T_{2}V_{4}^{\eta-1}\\T_{1}V_{2}^{\eta-1}=T_{2}V_{3}^{\eta-1} \end{cases} \implies Q_{1}+Q_{2}=nr(T_{1}-T_{2})\ln\frac{V_{2}}{V_{1}} \implies \eta=\frac{T_{1}-T_{2}}{T_{1}}=1-\frac{T_{2}}{T_{1}}$ [[原稿/物理化学/公式]]
所以理想气体的效率恒小于1 两个热源的温差越大则其效率越大
有由上述公式可推导出:$\frac{Q_{1}}{T_{1}}=-\frac{Q_{2}}{T_{2}}\implies \frac{Q_{1}}{T_{1}}+\frac{Q_{2}}{T_{2}}\leq0(可逆循环下取等号)\implies对于无限小循环,\frac{\delta Q_{1}}{T_{1}}+\frac{\delta Q_{2}}{T_{2}}\leq0$ 即卡诺循环的热温商之和=0 [[原稿/物理化学/公式]]
卡诺热机的效率是最大的
只有当可逆的时候热温商之和=0,其余时候<0(不可逆循环时),在两个恒定温差下的所有可逆热机效率都一致(都等于卡诺的)

# 熵
对于任意可逆循环,都可用无限多小的卡诺循环做近似
所以对于任意可逆循环:$\lim_{ \delta Q_{r} \to 0 } {\frac{\delta Q_{r}}{T}=0 \implies \oint \frac{\delta Q_{r}}{T}=0}$ [[原稿/物理化学/公式]]
## 熵的定义
因为环路积分=0,所以,$\frac{\delta Q_{r}}{T}$必定是某个函数的全微分
令其为熵:$dS=\frac{\delta Q_{r}}{T}\implies \Delta S=\frac{\int_{state 1}^{state 2}\delta Q_{r}}{T}$ [[原稿/物理化学/公式]]
熵是一个状态函数,广度量,单位为J/K
熵是可逆过程才能拿来计算,不能用不可逆过程的Q变化来加和计算(r=reversible ir=irreversible)
熵用来衡量系统混乱度
克劳修斯不等式:$\Delta S\geq \int_{state 1}^{state 2}{\frac{\delta Q}{T}} \begin{cases} >:任意不可逆\\=:任意可逆 \end{cases}$
意义：在不可逆过程中系统的熵变大于过程 的热温商，在可逆过程中系统的熵变等于过 程的热温商。即系统中不可能发生熵变小于 热温商的过程.是一切非敞开系统的普遍规律
熵增定理:在绝热情况下，系统发生不可逆过程时 , 其熵值增大 ; 系统发生可逆过程时 , 其熵值不变 ; 不 可能发生熵值减小的过程(绝热系统的熵不可能减少 )
对于孤立的系统:$\Delta S_{iso}=\Delta S_{sys}+\Delta S_{amb}\geq 0$ (隔离系统内的一切变化均朝熵增大的方向进行 , 也就是朝系统无序度增大的方向进行)
在隔离系统中:不可逆过程就是自发的
## 熵的计算 [[原稿/物理化学/公式]]
$dS=\frac{\delta Q_{r}}{T}\implies \delta Q_{r}=TdS \because \delta Q_{r}=dU+pdV=dH-Vdp\implies dS=\frac{dU+pdV}{T}=\frac{dH-Vdp}{T}\implies理想气体的pVT过程:{\begin{cases}\Delta S=nC_{V,m}\ln \frac{T_{2}}{T_{1}}+nR\ln \frac{V_{2}}{V_{1}}\\ \Delta S=nC_{p,m}\ln \frac{T_{2}}{T_{1}}+nR\ln \frac{p_{1}}{p_{2}}\\ \Delta S=nC_{V,m}\ln \frac{p_{2}}{p_{1}}+nC_{p,m}\ln \frac{V_{2}}{V_{1}}\end{cases}}$
对于恒容:$\Delta S=n\int_{T_{1}}^{T_{2}}C_{V,m}\frac{dT}{T}=nC_{V,m}\ln \frac{T_{2}}{T_{1}}$
对于恒压:$\Delta S=nC_{p,m}\ln \frac{T_{2}}{T_{1}}$ 同上推导
凝聚态:p忽略,近似恒压情况
## 相变熵的计算
### 分类
1. 可逆相变(平衡,T与p一一相对应,e.g.:水汽化)
	1. 可逆相变的计算:$\Delta_{\alpha}^{\beta}S=\frac{n\Delta_{\alpha}^{\beta}H_{m}}{T}$ 利用此时$Q_{p,m}=\Delta H_{m}$ [[原稿/物理化学/公式]]
2. 不可逆相变(e.g.:过冷水的凝结)
	1. 用pVT的变化+可逆相变的公式计算(设计过程)
	2. e.g.:使用凝聚态的公式算$\Delta S_{1},\Delta S_{2},\Delta S_{ir}=\Delta S_{1}+\Delta S_{2}+\Delta S_{r}$
3. 环境熵变:$\Delta=\frac{Q_{amb}}{T_{amb}}=-\frac{Q_{sys}}{T_{amb}}$ [[原稿/物理化学/公式]]
# 热三定律
设置S的零点:0K,凝聚态,完美晶体的$S^*=0$ 其余物质就能查到
## 标准摩尔反应熵
1. 公式:$\Delta _rS_{m}^\ominus(T)=\sum \nu_{B}S_{B}^\ominus(T)$ [[原稿/物理化学/公式]]
2. 在不同温度下,还是可以用状态函数法加和求,即$\Delta_{r}S_{m}^\ominus(T')=\Delta_{r}S_{m}^\ominus(T)+\Delta S,\Delta S用之前的公式求$
## 判断反应进行
方法:通过$\Delta S,\Delta A,\Delta G$
但是用熵变判断计算繁琐
### 亥姆霍兹函数 [[原稿/物理化学/公式]]
$dS\geq \frac{\delta Q}{T}\implies 对于恒温恒压W'=0,dS\geq \frac{dU}{T}\implies d(U-TS)\leq 0\implies 亥姆霍兹函数:A=U-TS$
是状态函数,广度量,单位J
$dA_{T,V}\leq 0 或\Delta A_{T,V}\leq 0才能发生 <0自发 =0可逆$
亥姆霍兹函数判据 : 恒温恒容且不作非体积功时 , 一切可能 自动进行的过程 , 其亥姆霍兹函数减小 , 而对于平衡过程 , 其 亥姆霍兹函数不变
根据热一定律:
1. $\Delta A_{T}=W_{r}$ 即恒温可逆过程系统的亥姆霍兹函数变等于过程的可 逆功
2. $\Delta A_{T,V}=W_{r}'$ 即恒温恒容可逆过程系统的亥姆霍兹函数变等于过程 的可逆非体积功
### 吉布斯函数 [[原稿/物理化学/公式]]
$同上,对于恒温恒容W'=0,\delta Q_{p}=dH\implies dH-TdS\leq 0\implies 吉布斯函数:G=H-TS$
性质同上
吉布斯函数判据:恒温恒压且不作非体积功时 , 吉 布斯函数减小的过程能够自动进行 , 吉布斯函数不变 时处于平衡状态 , 不可能发生吉布斯函数增大的过 程
同上,恒温恒压可逆过程系统的吉布斯函数变等于过程的可逆非体积功,即:$\Delta G_{T,p}=W_{r}'$
### 总览
![[原稿/物理化学/images/1.png]]
## 吉布斯函数的计算
### 标准摩尔生成吉布斯函数
记作$\Delta_{f}G_{m}^\ominus(B,\beta,T)$
标准态稳定单质,其$\Delta_{f}G_{m}^\ominus=0$
同理,一个反应的$\Delta_{r}G_{m}^\ominus=\sum \nu_{B}\Delta_{f}G_{m}^\ominus(B)$

# 热力学基本方程 [[原稿/物理化学/公式]]
## 不做非体积功,可逆
$\begin{cases}dU=\delta Q_{r}+\delta W_{r}=TdS-pdV\\ dH=d(U+pV)=dU+pdV+Vdp=TdS+Vdp\\ dA=d(U-TS)=-SdT-pdV(同上)\\ dG=-SdT+Vdp(重要)\end{cases}$
## 恒温下,理想气体,凝聚态
1. 恒温:$的G=Vdp$
2. 理想气体,推出:$\Delta G=\int_{p_{1}}^{p_{2}}Vdp=nRT\ln \frac{p_{2}}{p_{1}}$
3. 凝聚态:$\Delta G_{T}=V\Delta p\approx 0$
# 克-克方程
## 克拉珀龙方程
纯物质,两相平衡,此时必然有:$G_{m}(\alpha,T,p)=G_{m}(\beta,T,p)\implies \frac{dP}{dT}=\frac{S_{m}(\beta)-S_{m}(\alpha)}{V_{m}(\beta)-V_{m}(\alpha)}=\frac{\Delta_{\alpha}^{\beta}H_{m}}{T\Delta_{\alpha}^{\beta}V_{m}}$ [[原稿/物理化学/公式]]
表明了相平衡 压力随温度的变化率 , 适用于纯物质的任意两相平衡
固-液/固-固:$\Delta V_{m}\approx 0$
## 克劳修斯-克拉珀龙方程
从一相到气相,用pV=nRT
推出:$\frac{d\ln p }{dT}=\frac{\Delta_{\alpha}^{g.}H_{m}}{RT^2}\implies 积分得:\ln \frac{p_{2}}{p_{1}}=\frac{\Delta_{相变(最终为g.)}H_{m}^*}{R}\left( \frac{1}{T_{1}}-\frac{1}{T_{2}} \right)$ [[原稿/物理化学/公式]]
