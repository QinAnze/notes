[[原稿/物理化学/PDF/5-01化学反应方向-LR.pdf]]
[[原稿/物理化学/PDF/5-02标准平衡常数-LR.pdf]]
[[原稿/物理化学/PDF/5-03平衡常数及平衡组成的计算-LR (2).pdf]]
[[原稿/物理化学/PDF/5-04温度影响-LR.pdf]]
[[原稿/物理化学/PDF/5-05其它因素-LR.pdf]]

# 化学反应的方向
## 简述
1. 任何反应,都有:$\sum \nu_{B}B=0$
2. 恒温恒压下:$dG=\sum \mu_{B}dn_{B} \because d\xi=\frac{dn_{B}}{\nu_{B}}\therefore dG=\sum \nu_{B}\mu_{B}d\xi\implies \frac{\partial G}{\partial \xi}=\sum \nu_{B}\mu_{B}=\Delta_{r}G_{m}$ [[原稿/物理化学/公式]] 即为摩尔反应吉布斯函数
## 判断
$\Delta_{r}G_{m}\begin{cases}<0:反应正向进行\\=0:平衡\\>0:反应逆向能自发进行\end{cases}$
化学亲和势:$A=-\Delta_{r}G_{m}$ [[原稿/物理化学/公式]]
# 化学反应等温方程
## 压力商
$\because \mu_{B}=\mu_{B}^\ominus+RT\ln \frac{p_{B}}{p^\ominus} \therefore \Delta_{r}G_{m}=\sum \nu_{B}\mu_{B}^\ominus+\sum \nu_{B}RT\ln \frac{p_{B}}{p^\ominus}=\Delta_{r}G_{m}^\ominus+RT\ln \Pi\left( \frac{p_{B}}{p^\ominus} \right)^{\nu_{B}}\implies 令J_{p}=\Pi\left( \frac{p_{B}}{p^\ominus} \right)^{\nu_{B}} 称为压力商$ [[原稿/物理化学/公式]]
e.g.:对于$\ce{N2+3H2<=>2NH3}$ 其$J_{p}=\frac{\left( \frac{p_{NH_{3}}}{p^\ominus} \right)^2}{\left( \frac{p_{N_{2}}}{p^\ominus} \right)\left( \frac{p_{H_{2}}}{p^\ominus} \right)^3}$
## 等温方程
$\Delta_{r}G_{m}=\Delta_{r}G_{m}^\ominus+RT\ln J_{p}$ [[原稿/物理化学/公式]]
当反应达到平衡态时,令$K^\ominus=J_{p}^{eq}$ [[原稿/物理化学/公式]] 称作标准平衡常数
又:平衡时,$\Delta_{r}G_{m}=0\implies \Delta_{r}G_{m}^\ominus=-RT\ln K^\ominus\implies K^\ominus=\exp\left( -\frac{\Delta_{r}G_{m}^\ominus}{RT} \right)$ [[原稿/物理化学/公式]] 其中exp是求e的指数的意思
## 标准平衡常数
仅为温度的函数
量纲为1
与反应方程的系数有关,比如A=2B与0.5A=B,其两个K之间差了一个平方(方程式乘除变成K的指数)
仅包括气相(有分压),不考虑凝聚相与离子水溶液
## 产气分解反应的参数
e.g.:$\ce{CaCO3->[\Delta]CaO+CO2 ^}$,其$K^\ominus=\frac{p(CO_{2})}{p^\ominus},p(CO_{2})称作CaCO_{3}的分解压,若p_{CO_{2}}=p_{amb}则此时的温度为分解温度$
## 测定$K^\ominus$
通过测定对应物理量来计算K,比如测分压
平衡测定的前提是确保化学反应已经达到平衡
## 转化率与产率
1. 转化率:$\frac{某反应物消耗掉的数量}{该反应物的原始数量}$
2. 产率:$\frac{转化为指定产物的某反应物的数量}{该反应物的原始数量}$
# 温度对$K^\ominus$的影响
## 范特霍夫方程
将吉布斯方程用于标准压力下,得:$\frac{d\ln K^\ominus}{dT}=\frac{\Delta_{r}H_{m}^\ominus}{RT^2}$ [[原稿/物理化学/公式]] 称作范特霍夫等压方程
积分得:$\ln K^\ominus=-\frac{\Delta_{r}H_{m}^\ominus}{RT}+C \therefore \begin{cases}放热反应:\Delta_{r}H_{m}^\ominus<0,T升高,K^\ominus减小,\therefore 升温对反应不利 \\ 吸热反应:升温对反应有利 \end{cases}$
如果反应前后热容变化很小/温度范围不大,则$\Delta_{r}H_{m}^\ominus$可以看作与温度无关,此时:$\ln \frac{K_{2}^\ominus}{K_{1}^\ominus}=-\frac{\Delta_{r}H_{m}^\ominus}{R}\left( \frac{1}{T_{2}} -\frac{1}{T_{1}}\right)=\frac{\Delta_{r}H_{m}^\ominus}{R}\left( \frac{1}{T_{1}} -\frac{1}{T_{2}}\right)$ [[原稿/物理化学/公式]]