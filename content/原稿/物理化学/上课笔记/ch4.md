[[原稿/物理化学/PDF/4-01偏摩尔量+化学势-LR-2.pdf]]
[[原稿/物理化学/PDF/4-03气体组分的化学势+逸度-LR.pdf]]
[[原稿/物理化学/PDF/4-05拉氏、亨氏定律-LR.pdf]]
[[原稿/物理化学/PDF/4-06理想液态混合物-LR.pdf]]
[[原稿/物理化学/PDF/4-07理想稀溶液-LR.pdf]]
[[原稿/物理化学/PDF/4-08活度与活度因子-LR.pdf]]
[[原稿/物理化学/PDF/4-09稀溶液的依数性-LR.pdf]]

# 偏摩尔量
## 解释
不同组分的分子的结 构 , 大小和性质不同 , 使纯 态 (B-B, C-C) 和混合态 (B- B, C-C, B-C) 的分子间距不 同 ( 涉及 V 等 ), 分子间相 互作用能也不同 ( 涉及 U, H, S, A, G 等 ).
所以,偏摩尔体积不等于摩尔体积.($V_{B}\neq V_{m,B}^*$)
对于多组分:$V=\sum n_{B}V_{B}$ [[原稿/物理化学/公式]]
## 偏摩尔体积
若含有多组分(设有B,C),V与T,p有关,则由偏导数知:$dV=\left( \frac{\partial V}{\partial T} \right)_{p,n_{B},n_{C}}+\left( \frac{\partial V}{\partial p} \right)_{T,n_{B},n_{C}}+\left( \frac{\partial V}{\partial n_{B}} \right)_{p,n_{C},T}+\left( \frac{\partial V}{\partial n_{C}} \right)_{p,T,n_{B}} \implies 偏摩尔体积:V_{B}=(\frac{\partial V}{\partial n_{B}})_{T,p,n_{C}}$ [[原稿/物理化学/公式]]
推广到其他广延量都可以(U,H,S,A,G) e.g.:$G_B=(\frac{\partial G}{\partial n_{B}})_{T,p,n_{C}}$

### 注意
只有研究混合物才有偏导量,广度量才有偏摩尔量(但是摩尔量本身是强度量)
偏摩尔量强调:恒T,p
# 化学势
## 公式 [[原稿/物理化学/公式]]
$\mu_{B}\equiv \left( \frac{\partial G}{\partial n_{B}} \right)_{T,p,n_{C}}$ 此为化学势的定义式
$dG=\left( \frac{\partial G}{\partial T} \right)dT+\left( \frac{\partial G}{\partial p} \right)dp+\sum\left( \frac{\partial G}{\partial n_{B}} \right)dn_{B} \because\frac{\partial G}{\partial T}=-S,\frac{\partial G}{\partial p}=V\implies dG=-SdT+Vdp+\sum \mu_{B}dn_{B}$ [[原稿/物理化学/公式]] 用于计算单相多组分系统的G
同理:$$\begin{cases}
dU=TdS-pdV+\sum \mu_{B}dn_{B}\\
dH=TdS+Vdp+\sum \mu_{B}dn_{B}\\
dA=-SdT-pdV+\sum \mu_{B}dn_{B}
\end{cases}$$
又可得:$\mu_{B}=\left( \frac{\partial U}{\partial n_{B}} \right)_{S,V,n_{C}}=\left( \frac{\partial H}{\partial n_{B}} \right)_{S,p,n_{C}}=\left( \frac{\partial A}{\partial n_{B}} \right)_{T,V,n_{C}}=\left( \frac{\partial G}{\partial n_{B}} \right)_{T,p,n_{C}}$
对应着各种方法计算化学势(在不同条件下)
多相系统:对应公式后面的$\sum \mu_{B}dn_{B}$对物质和相求两次和,变成:$$\sum_{\alpha}^B\mu_{B}(\alpha)dn_{B}(\alpha)$$
## 化学势判据
$$\sum_{\alpha}^B\mu_{B}(\alpha)dn_{B}(\alpha)\leq 0,此时是自发或平衡的$$
在恒温恒压下若任一物质 B 在两相中的化学势 不相等 , 则该组分必然从化学势高的那一相向化学势 低的那一相转移 , 即朝着化学势减小的方向进行 : 若 每一组分在两相的化学势都分别相等 , 则两相处于平 衡状态 

## 气体组分化学势 [[原稿/物理化学/公式]]
1. 纯理想气体,恒温:$\mu^*(pg.)=\mu^\ominus(g.)+RT\ln \frac{p}{p^\ominus}$
2. 混合物理想气体任何一个组分:$\mu^*_{B}(pg.)=\mu^\ominus_{B}(g.)+RT\ln \frac{p_{B}}{p^\ominus},其中p_{B}=y_{B}p$
3. 纯态真实气体:$\mu^*(g.)=\mu^\ominus(g.)+RT\ln \frac{p}{p^\ominus}+\int_{0}^p\left[ V_{m}^*(g.)-\frac{RT}{p} \right]dp$
4. 混合组分同理
## 逸度与逸度因子 [[原稿/物理化学/公式]]
定义逸度因子$\varphi\implies分逸度因子\varphi_{B}$
逸度:$p\varphi=\tilde{p}\implies 分逸度p_{B}\varphi_{B}=\tilde{p_{B}}$
所以,真实的气体组分化学势也能表示成:$\mu^*=\mu^\ominus+RT\ln \frac{\tilde{p}}{p^\ominus}$
# 拉乌尔定律与亨利定律
## 各种物质分数 [[原稿/物理化学/公式]]
$\begin{cases}摩尔分数:x_{B}=\frac{n_{B}}{\sum m_{B}}\\质量分数:\omega _{B}=\frac{m_{B}}{\sum m_{B}}\\浓度:c_{B}=\frac{n_{B}}{V}\\摩尔浓度:b_{B}=\frac{n_{B}}{m_{A}}\end{cases}$ 注意:B为溶质,A为溶剂
## 拉乌尔定律
假设有一个T一定的体系,有溶剂A和溶质B,稀溶液(只适用稀溶液) [[原稿/物理化学/为何只适用稀溶液]] 分为溶液部分和气体部分(蒸汽)
此时有:$p_{A}=p_{A}^*x_{A}$ [[原稿/物理化学/公式]]
定义:稀溶液中溶剂 A 的蒸气压等于相 同温度下 , 该纯溶剂的饱和蒸气压 $p^*_{A}$与该溶液中溶剂的摩尔分数 $x_{A}$ 的 乘积
适用于计算溶剂的蒸汽分压
## 亨利定律
同上体系
$p_{B}=k_{x,B}x_{B}或p_{B}=k_{b,B}b_{B}$ [[原稿/物理化学/公式]]
定义:一定温度下 , 稀溶液中挥发性溶质 B 在平 衡气相中的分压力 $p_{B}$ 与该溶质 B 在平衡液相中的摩尔 分数 $x_{B}$ 成正比
其中,$k_{x,B}和k_{b,B}$是亨利常数,与T,溶剂,溶质的性质有关
适用于计算溶质的蒸汽分压
# 理想液态混合物
## 定义
任一组分都有$p_{B}=p_{B}^*x_{B}$
分子作用力和大小相同,各组分等同对待，不分溶质和溶剂
严格的理想混合物是不存在的，但某些结构上的异构体的 混合物，如 o- 二甲苯与 p- 二甲苯 ...... 可认为是理想混 合物
## 性质 [[原稿/物理化学/公式]]
1. 此时,$\mu_{B(l.)}=\mu_{B(g.)}=\mu_{B(g.)}^\ominus+RT\ln \frac{p_{B}}{p^\ominus}=\mu_{B(g.)}^\ominus+RT\ln \frac{p_{B}^*}{p^\ominus}+RT\ln x_{B}=\mu_{B(l.)}^*+RT\ln x_{B}$ 这是理想液态混合物中任意组分 B 的化学势表达 式
2. 如果是纯液体:$\mu_{B(l.)}=\mu_{B(l.)}=\mu_{B(l.)}^*+RT\ln x_{B}+\int_{p^\ominus}^pV^*_{m,B(l.)}dp\approx \mu_{B(l.)}^\ominus+RT\ln x_{B}$
3. 混合过程的吉布斯函数:$\Delta_{mix}G=\sum n_{B}\mu_{B(l.)}-\sum n_{B}\mu_{B(l.)}^*=RT\sum n_{B}\ln x_{B} \because x_{B}\in(0,1)\therefore \Delta_{mix}G<0 是自发过程$
4. 又:$V=\frac{\partial G}{\partial p}\implies \Delta_{mix}V=\frac{\partial \Delta_{mix}G}{\partial p}=0$
5. 同理,$\begin{cases}\Delta_{mix}S=-R\sum _{B}\ln B\\ \Delta_{mix}A=RT\sum n_{B}\ln B=\Delta_{mix}G\\ \Delta_{mix}V=\Delta_{mix}U=\Delta_{mix}H=0\end{cases}$
# 理想稀溶液
## 定义 [[原稿/物理化学/公式]]
一定温度下 , 溶剂符合拉乌尔定律 , 溶 质符合亨利定律的无限稀薄溶液 .
在理想稀溶液中 溶质分子间距离很远 , 溶剂和溶质分子周围几乎全是 溶剂分子
$p=p_{A}+p_{B}=p^*_{A}x_{A}+k_{b,B}b_{B}$
此时也有$\mu_{A(l.)}=\mu_{A(l.)}^*(或\mu_{A(l.)}^\ominus取约等于)+RT\ln x_{A}$
且:$x_{A}=\frac{n_{A}}{n_{A}+\sum n_{B}}=\frac{1}{1+M_{A}\sum \frac{n_{B}}{m_{A}}}=\frac{1}{1+M_{A}\sum b_{B}}$
带入得:$\mu_{A(l.)}=\mu_{A(l.)}^*-RTM_{A}\sum b_{B}$
对于B:$\mu_{B(l.)}=\mu_{B(l.)}^\ominus+\begin{cases}RT\ln \frac{k_{x,B}}{p^\ominus}+RT\ln x_{B}\\RT\ln \frac{k_{b,B}b^\ominus}{p^\ominus}+RT\ln \frac{b_{B}}{b^\ominus}\\RT\ln \frac{k_{c,B}b^\ominus}{p^\ominus}+RT\ln \frac{c_{B}}{c^\ominus}\end{cases}=\begin{cases}\mu_{x,B}^\ominus+RT\ln x_{B}\\\mu_{b,B}^\ominus+RT\ln \frac{b_{B}}{b^\ominus}\\\mu_{c,B}^\ominus+RT\ln \frac{c_{B}}{c^\ominus}\end{cases}$
一般$b^\ominus=c^\ominus=1(数值)$
# 活度和活度因子
## 定义 [[原稿/物理化学/公式]]
1. 活度因子:$理想x_{B}\to真实x_{B}f_{B},f_B是活度因子$
2. 活度:$a_{B}=x_{B}f_{B}$
3. $f_{B}$ 反映了真实液态 混合物中 B 偏离理 想的程度
4. 还有渗透因子,用来修正真实情况下的式子
# 稀溶液的依数性
## 定义
稀溶液具有的某些性质仅与一定 量溶液中溶质的质点数有关，而与溶质的本性无关
## 表现 [[原稿/物理化学/公式]]
1. 蒸气压下降:$\Delta p=p_{A}^*-p_{A}=p_{A}^*x_{B}$
2. 凝固点降低:$\Delta T_{f}=T_{f}^*-T_{f}=K_{f}b_{B}$
3. 沸点升高:$\Delta T_{b}=K_{b}b_{B}$
4. 渗透压
	1. 渗透压 : 渗透平衡时 , 溶剂液面和同一水平的溶液 截面上所受的压力之差 , 用 $\Pi$ 表示 
	2. 范特霍夫公式:$\Pi V=n_{B}RT\implies\Pi=c_{B}RT$
	3. 分类:
		1. 渗透:$\Delta p<\Pi$
		2. 渗透平衡:$\Delta p=\Pi$
		3. 反渗透:$\Delta p>\Pi$
