# 两种 DNA 氢键：Watson–Crick 与 Hoogsteen

> **一句话**：两者不是"同一种氢键的强弱版本"，而是同一对碱基**用不同的"面"、在不同构象下**形成的两套互补氢键网络。
> Watson–Crick（WC）用嘌呤的 **WC 面**（A：N1、N6；G：N1、N2、O6）去配嘧啶的 WC 面，嘌呤保持 **anti**；
> Hoogsteen 用嘌呤的 **Hoogsteen 面**（A：N7、N6；G：N7、O6），嘌呤翻成 **syn**。

---

## 一、对照表（先看结论）

| 项目 | Watson–Crick | Hoogsteen |
|---|---|---|
| 嘌呤糖苷二面角 | anti（χ ≈ −120°） | syn（χ ≈ +60°） |
| 嘌呤用的面 | WC 面：N1、N6/N2、O6 | Hoogsteen 面：N7、N6/O6 |
| 嘧啶用的面 | WC 面：N3、O2、O4/N4 | 仍是同一个 WC 面 |
| A·T 氢键数 | 2 条 | 2 条（只把受体 N1 换成 N7） |
| G·C 氢键数 | 3 条 | 2 条（且常需 C 质子化成 C⁺） |
| C1′–C1′ | ≈ 10.5 Å | ≈ 8.6 Å（更短） |
| 糖苷键夹角 | 较小，碱基对位于螺旋轴附近 | ≈ 80°，碱基对偏向**大沟** |
| 稳定性 | 常规、最稳定 | 高能态；A\*T 可瞬态存在，G\*C 更依赖 C⁺ 或特殊环境 |
| 常见场合 | B-DNA 双螺旋、复制转录 | 三链第三股、G-四链体、蛋白–DNA、损伤/错配、瞬态平衡 |
| 记号 | A–T、G≡C | A\*T、G\*C⁺ |

> 记号说明：IUPAC 建议用"•"表示任意非共价配对；文献中常用"\*"专指 Hoogsteen，用"–"或"□"指 WC。读文献时要看上下文。

---

## 二、Watson–Crick 配对的形成特点

1. **构象前提**：两个碱基共平面，嘌呤保持 anti，两条糖苷键位于同一侧（都朝小沟），C1′–C1′ ≈ 10.5 Å，碱基对横跨螺旋轴。
2. **面互补**：嘌呤的 WC 面（A：N1 受体、N6–H 供体；G：O6 受体、N1–H 与 N2–H 供体）正对嘧啶的 WC 面（T：N3–H 供体、O4 受体；C：N4–H₂ 供体、N3 与 O2 受体）。
3. **氢键几何**：供体–受体距离约 2.8–3.0 Å，接近直线，方向性好，所以键能利用效率高。
4. **结果**：A·T 两条氢键，G·C 三条氢键；G·C 更稳定。大沟侧露出嘌呤 N7/O6（A 为 N6）和嘧啶 N4/O4，小沟侧露出嘌呤 N2/N3 与嘧啶 O2——这决定了蛋白如何"读"碱基序列。
5. **整体稳定**：横向靠氢键，纵向靠碱基堆积力；堆积力是双螺旋稳定的主要因素。

---

## 三、Hoogsteen 配对的形成特点

1. **构象前提**：嘌呤绕 N9–C1′ 糖苷键翻转约 180°（anti → syn），把五元环一侧的 **N7**（连同 C6 上的 N6–H 或 O6）送到原来大沟一侧的配对位置；嘧啶保持 anti。
2. **面互补**：嘌呤 Hoogsteen 面 × 嘧啶 WC 面（若嘧啶也翻成 syn、改用其 N3/C2 面，则称 reverse Hoogsteen）。
3. **氢键构成**：
   - **A\*T**：A N7 接受 T N3–H；A N6–H 仍供给 T O4。仍是 2 条，只是把受体由 N1 换成了 N7，A 的 N1 因此"闲置"（可质子化或被识别）。
   - **G\*C**：翻转后 G 只有 O6、N7 两个受体可用（N1–H、N2–H 转向骨架一侧），最多只能形成 2 条氢键；中性 C 由 N4–H₂ 供氢，若 C 的 N3 被质子化（C⁺，pKa ≈ 4.2），则由 N3–H⁺ 向 O6 供氢、N4–H 向 N7 供氢，键更强——这就是三链中 **C⁺·G·C** 只在酸性条件下稳定的原因。
4. **几何后果**：C1′–C1′ 缩短到 ≈ 8.6 Å，糖苷键夹角增大到 ≈ 80°，碱基对整体移向大沟，局部骨架被"挤压"，需要双链局部变形才能容纳。
5. **能量学**：syn 构象本身有能量代价，加上骨架变形，Hoogsteen 态是**高能态**。A\*T 与 WC 氢键数相同，代价相对小，所以能在 CA、TA 等步中与 WC 瞬态平衡（占据约 0.1%–1%，毫秒量级，可用 NMR 弛豫离散检测）；G\*C 少一条氢键，更少见、更依赖 C⁺ 质子化或蛋白/配体稳定。

---

## 四、图示

### 图 1　四种配对的氢键与几何对比

（虚线 = 氢键；彩色边 = 嘌呤实际参与配对的面；黑点 = C1′）

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1120 720" width="1120" height="720" style="max-width:100%;height:auto">
<rect x="0" y="0" width="1120" height="720" fill="#ffffff"/>
<rect x="10" y="10" width="544" height="344" rx="18" fill="#fcfdff" stroke="#dfe6f0" stroke-width="1.5"/>
<text x="282.0" y="42.0" font-family="Noto Sans CJK SC" font-size="19" fill="#1f3b57" text-anchor="middle" font-weight="bold">① Watson–Crick　A·T</text>
<text x="282.0" y="64.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#6b7d92" text-anchor="middle" font-weight="normal">嘌呤 anti ｜ 嘧啶 anti ｜ C1′–C1′ ≈ 10.5 Å ｜ 碱基对位于螺旋轴心</text>
<polygon points="133.2,150.0 94.0,136.0 74.0,173.0 94.0,210.0 133.2,196.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="2.5" />
<polygon points="173.0,127.0 133.2,150.0 133.2,196.0 173.0,219.0 212.8,196.0 212.8,150.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="2.5" />
<line x1="133.2" y1="150" x2="133.2" y2="196" stroke="#3f6b9e" stroke-width="2.5"/>
<line x1="212.8" y1="150" x2="212.8" y2="196" stroke="#2f6fb3" stroke-width="16" opacity="0.18" stroke-linecap="round"/>
<line x1="212.8" y1="150" x2="212.8" y2="196" stroke="#2f6fb3" stroke-width="6" stroke-linecap="round"/>
<text x="173.0" y="167.0" font-family="Noto Sans CJK SC" font-size="25" fill="#23405f" text-anchor="middle" font-weight="bold">A</text>
<text x="173.0" y="243.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#6d7d90" text-anchor="middle" font-weight="bold">anti</text>
<polygon points="473.0,147.0 428.0,121.0 383.0,147.0 383.0,199.0 428.0,225.0 473.0,199.0" fill="#fdeeee" stroke="#a55252" stroke-width="2.5" />
<text x="428.0" y="182.0" font-family="Noto Sans CJK SC" font-size="22" fill="#7a2b2b" text-anchor="middle" font-weight="bold">T</text>
<line x1="220.8" y1="143.0" x2="375.0" y2="143.0" stroke="#8a94a3" stroke-width="2.2" stroke-dasharray="8 5"/>
<circle cx="364.0" cy="143.0" r="2.8" fill="#8a94a3"/>
<text x="223.8" y="135.0" font-family="Noto Sans CJK SC" font-size="12" fill="#23405f" text-anchor="start" font-weight="bold">N1</text>
<text x="372.0" y="135.0" font-family="Noto Sans CJK SC" font-size="12" fill="#7a2b2b" text-anchor="end" font-weight="bold">N3–H</text>
<line x1="220.8" y1="199.0" x2="375.0" y2="199.0" stroke="#8a94a3" stroke-width="2.2" stroke-dasharray="8 5"/>
<circle cx="231.8" cy="199.0" r="2.8" fill="#8a94a3"/>
<text x="223.8" y="191.0" font-family="Noto Sans CJK SC" font-size="12" fill="#23405f" text-anchor="start" font-weight="bold">N6–H</text>
<text x="372.0" y="191.0" font-family="Noto Sans CJK SC" font-size="12" fill="#7a2b2b" text-anchor="end" font-weight="bold">O4</text>
<line x1="78" y1="185" x2="99" y2="257" stroke="#3b3b3b" stroke-width="6" stroke-linecap="round"/>
<circle cx="99" cy="257" r="7" fill="#3b3b3b"/>
<line x1="428" y1="225" x2="428" y2="257" stroke="#3b3b3b" stroke-width="6" stroke-linecap="round"/>
<circle cx="428" cy="257" r="7" fill="#3b3b3b"/>
<text x="85.0" y="262.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#3b3b3b" text-anchor="end" font-weight="normal">C1′</text>
<text x="440.0" y="262.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#3b3b3b" text-anchor="start" font-weight="normal">C1′</text>
<line x1="99" y1="285" x2="428" y2="285" stroke="#b3bcc9" stroke-width="1.5" stroke-dasharray="4 4"/>
<text x="263.5" y="302.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#5b6b7f" text-anchor="middle" font-weight="bold">C1′–C1′ ≈ 10.5 Å</text>
<text x="169.0" y="109.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#2f6fb3" text-anchor="middle" font-weight="bold">配对面：嘌呤 WC 面</text>
<rect x="566" y="10" width="544" height="344" rx="18" fill="#fcfdff" stroke="#dfe6f0" stroke-width="1.5"/>
<text x="838.0" y="42.0" font-family="Noto Sans CJK SC" font-size="19" fill="#1f3b57" text-anchor="middle" font-weight="bold">② Hoogsteen　A*T</text>
<text x="838.0" y="64.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#6b7d92" text-anchor="middle" font-weight="normal">嘌呤 syn ｜ 嘧啶 anti ｜ C1′–C1′ ≈ 8.6 Å ｜ 糖苷键夹角 θ ≈ 80°</text>
<polygon points="768.8,150.0 808.0,136.0 828.0,173.0 808.0,210.0 768.8,196.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="2.5" />
<polygon points="729.0,127.0 689.2,150.0 689.2,196.0 729.0,219.0 768.8,196.0 768.8,150.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="2.5" />
<line x1="768.8" y1="150" x2="768.8" y2="196" stroke="#3f6b9e" stroke-width="2.5"/>
<polyline points="808,136 828,173 808,210" fill="none" stroke="#c9761b" stroke-width="16" opacity="0.18" stroke-linecap="round" stroke-linejoin="round"/>
<polyline points="808,136 828,173 808,210" fill="none" stroke="#c9761b" stroke-width="6" stroke-linecap="round" stroke-linejoin="round"/>
<text x="729.0" y="167.0" font-family="Noto Sans CJK SC" font-size="25" fill="#23405f" text-anchor="middle" font-weight="bold">A</text>
<text x="729.0" y="243.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#6d7d90" text-anchor="middle" font-weight="bold">syn</text>
<polygon points="1029.0,147.0 984.0,121.0 939.0,147.0 939.0,199.0 984.0,225.0 1029.0,199.0" fill="#fdeeee" stroke="#a55252" stroke-width="2.5" />
<text x="984.0" y="182.0" font-family="Noto Sans CJK SC" font-size="22" fill="#7a2b2b" text-anchor="middle" font-weight="bold">T</text>
<line x1="836.0" y1="143.0" x2="931.0" y2="143.0" stroke="#8a94a3" stroke-width="2.2" stroke-dasharray="8 5"/>
<circle cx="920.0" cy="143.0" r="2.8" fill="#8a94a3"/>
<text x="839.0" y="135.0" font-family="Noto Sans CJK SC" font-size="12" fill="#23405f" text-anchor="start" font-weight="bold">N7</text>
<text x="928.0" y="135.0" font-family="Noto Sans CJK SC" font-size="12" fill="#7a2b2b" text-anchor="end" font-weight="bold">N3–H</text>
<line x1="836.0" y1="199.0" x2="931.0" y2="199.0" stroke="#8a94a3" stroke-width="2.2" stroke-dasharray="8 5"/>
<circle cx="847.0" cy="199.0" r="2.8" fill="#8a94a3"/>
<text x="839.0" y="191.0" font-family="Noto Sans CJK SC" font-size="12" fill="#23405f" text-anchor="start" font-weight="bold">N6–H</text>
<text x="928.0" y="191.0" font-family="Noto Sans CJK SC" font-size="12" fill="#7a2b2b" text-anchor="end" font-weight="bold">O4</text>
<line x1="824" y1="185" x2="841" y2="257" stroke="#3b3b3b" stroke-width="6" stroke-linecap="round"/>
<circle cx="841" cy="257" r="7" fill="#3b3b3b"/>
<line x1="984" y1="225" x2="984" y2="257" stroke="#3b3b3b" stroke-width="6" stroke-linecap="round"/>
<circle cx="984" cy="257" r="7" fill="#3b3b3b"/>
<text x="853.0" y="262.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#3b3b3b" text-anchor="start" font-weight="normal">C1′</text>
<text x="996.0" y="262.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#3b3b3b" text-anchor="start" font-weight="normal">C1′</text>
<line x1="841" y1="285" x2="984" y2="285" stroke="#b3bcc9" stroke-width="1.5" stroke-dasharray="4 4"/>
<text x="912.5" y="302.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#5b6b7f" text-anchor="middle" font-weight="bold">C1′–C1′ ≈ 8.6 Å</text>
<text x="751.0" y="109.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#c9761b" text-anchor="middle" font-weight="bold">配对面：嘌呤 Hoogsteen 面</text>
<rect x="10" y="366" width="544" height="344" rx="18" fill="#fcfdff" stroke="#dfe6f0" stroke-width="1.5"/>
<text x="282.0" y="398.0" font-family="Noto Sans CJK SC" font-size="19" fill="#1f3b57" text-anchor="middle" font-weight="bold">③ Watson–Crick　G·C</text>
<text x="282.0" y="420.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#6b7d92" text-anchor="middle" font-weight="normal">嘌呤 anti ｜ 嘧啶 anti ｜ 三条氢键 ｜ C1′–C1′ ≈ 10.5 Å</text>
<polygon points="133.2,506.0 94.0,492.0 74.0,529.0 94.0,566.0 133.2,552.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="2.5" />
<polygon points="173.0,483.0 133.2,506.0 133.2,552.0 173.0,575.0 212.8,552.0 212.8,506.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="2.5" />
<line x1="133.2" y1="506" x2="133.2" y2="552" stroke="#3f6b9e" stroke-width="2.5"/>
<line x1="212.8" y1="506" x2="212.8" y2="552" stroke="#2f6fb3" stroke-width="16" opacity="0.18" stroke-linecap="round"/>
<line x1="212.8" y1="506" x2="212.8" y2="552" stroke="#2f6fb3" stroke-width="6" stroke-linecap="round"/>
<text x="173.0" y="523.0" font-family="Noto Sans CJK SC" font-size="25" fill="#23405f" text-anchor="middle" font-weight="bold">G</text>
<text x="173.0" y="599.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#6d7d90" text-anchor="middle" font-weight="bold">anti</text>
<polygon points="473.0,503.0 428.0,477.0 383.0,503.0 383.0,555.0 428.0,581.0 473.0,555.0" fill="#fdeeee" stroke="#a55252" stroke-width="2.5" />
<text x="428.0" y="538.0" font-family="Noto Sans CJK SC" font-size="22" fill="#7a2b2b" text-anchor="middle" font-weight="bold">C</text>
<line x1="220.8" y1="485.0" x2="375.0" y2="485.0" stroke="#8a94a3" stroke-width="2.2" stroke-dasharray="8 5"/>
<circle cx="364.0" cy="485.0" r="2.8" fill="#8a94a3"/>
<text x="223.8" y="477.0" font-family="Noto Sans CJK SC" font-size="12" fill="#23405f" text-anchor="start" font-weight="bold">O6</text>
<text x="372.0" y="477.0" font-family="Noto Sans CJK SC" font-size="12" fill="#7a2b2b" text-anchor="end" font-weight="bold">N4–H</text>
<line x1="220.8" y1="529.0" x2="375.0" y2="529.0" stroke="#8a94a3" stroke-width="2.2" stroke-dasharray="8 5"/>
<circle cx="231.8" cy="529.0" r="2.8" fill="#8a94a3"/>
<text x="223.8" y="521.0" font-family="Noto Sans CJK SC" font-size="12" fill="#23405f" text-anchor="start" font-weight="bold">N1–H</text>
<text x="372.0" y="521.0" font-family="Noto Sans CJK SC" font-size="12" fill="#7a2b2b" text-anchor="end" font-weight="bold">N3</text>
<line x1="220.8" y1="573.0" x2="375.0" y2="573.0" stroke="#8a94a3" stroke-width="2.2" stroke-dasharray="8 5"/>
<circle cx="231.8" cy="573.0" r="2.8" fill="#8a94a3"/>
<text x="223.8" y="565.0" font-family="Noto Sans CJK SC" font-size="12" fill="#23405f" text-anchor="start" font-weight="bold">N2–H</text>
<text x="372.0" y="565.0" font-family="Noto Sans CJK SC" font-size="12" fill="#7a2b2b" text-anchor="end" font-weight="bold">O2</text>
<line x1="78" y1="541" x2="99" y2="613" stroke="#3b3b3b" stroke-width="6" stroke-linecap="round"/>
<circle cx="99" cy="613" r="7" fill="#3b3b3b"/>
<line x1="428" y1="581" x2="428" y2="613" stroke="#3b3b3b" stroke-width="6" stroke-linecap="round"/>
<circle cx="428" cy="613" r="7" fill="#3b3b3b"/>
<text x="85.0" y="618.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#3b3b3b" text-anchor="end" font-weight="normal">C1′</text>
<text x="440.0" y="618.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#3b3b3b" text-anchor="start" font-weight="normal">C1′</text>
<line x1="99" y1="641" x2="428" y2="641" stroke="#b3bcc9" stroke-width="1.5" stroke-dasharray="4 4"/>
<text x="263.5" y="658.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#5b6b7f" text-anchor="middle" font-weight="bold">C1′–C1′ ≈ 10.5 Å</text>
<text x="169.0" y="465.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#2f6fb3" text-anchor="middle" font-weight="bold">配对面：嘌呤 WC 面</text>
<rect x="566" y="366" width="544" height="344" rx="18" fill="#fcfdff" stroke="#dfe6f0" stroke-width="1.5"/>
<text x="838.0" y="398.0" font-family="Noto Sans CJK SC" font-size="19" fill="#1f3b57" text-anchor="middle" font-weight="bold">④ Hoogsteen　G*C+</text>
<text x="838.0" y="420.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#6b7d92" text-anchor="middle" font-weight="normal">嘌呤 syn ｜ 嘧啶 anti（N3 质子化）｜ 两条氢键 ｜ 三螺旋/酸性条件下的形式</text>
<polygon points="768.8,506.0 808.0,492.0 828.0,529.0 808.0,566.0 768.8,552.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="2.5" />
<polygon points="729.0,483.0 689.2,506.0 689.2,552.0 729.0,575.0 768.8,552.0 768.8,506.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="2.5" />
<line x1="768.8" y1="506" x2="768.8" y2="552" stroke="#3f6b9e" stroke-width="2.5"/>
<polyline points="808,492 828,529 808,566" fill="none" stroke="#c9761b" stroke-width="16" opacity="0.18" stroke-linecap="round" stroke-linejoin="round"/>
<polyline points="808,492 828,529 808,566" fill="none" stroke="#c9761b" stroke-width="6" stroke-linecap="round" stroke-linejoin="round"/>
<text x="729.0" y="523.0" font-family="Noto Sans CJK SC" font-size="25" fill="#23405f" text-anchor="middle" font-weight="bold">G</text>
<text x="729.0" y="599.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#6d7d90" text-anchor="middle" font-weight="bold">syn</text>
<polygon points="1029.0,503.0 984.0,477.0 939.0,503.0 939.0,555.0 984.0,581.0 1029.0,555.0" fill="#fdeeee" stroke="#a55252" stroke-width="2.5" />
<text x="984.0" y="538.0" font-family="Noto Sans CJK SC" font-size="22" fill="#7a2b2b" text-anchor="middle" font-weight="bold">C+</text>
<line x1="836.0" y1="503.0" x2="931.0" y2="503.0" stroke="#8a94a3" stroke-width="2.2" stroke-dasharray="8 5"/>
<circle cx="920.0" cy="503.0" r="2.8" fill="#8a94a3"/>
<text x="839.0" y="495.0" font-family="Noto Sans CJK SC" font-size="12" fill="#23405f" text-anchor="start" font-weight="bold">O6</text>
<text x="928.0" y="495.0" font-family="Noto Sans CJK SC" font-size="12" fill="#7a2b2b" text-anchor="end" font-weight="bold">N3–H+</text>
<line x1="836.0" y1="555.0" x2="931.0" y2="555.0" stroke="#8a94a3" stroke-width="2.2" stroke-dasharray="8 5"/>
<circle cx="920.0" cy="555.0" r="2.8" fill="#8a94a3"/>
<text x="839.0" y="547.0" font-family="Noto Sans CJK SC" font-size="12" fill="#23405f" text-anchor="start" font-weight="bold">N7</text>
<text x="928.0" y="547.0" font-family="Noto Sans CJK SC" font-size="12" fill="#7a2b2b" text-anchor="end" font-weight="bold">N4–H</text>
<line x1="824" y1="541" x2="841" y2="613" stroke="#3b3b3b" stroke-width="6" stroke-linecap="round"/>
<circle cx="841" cy="613" r="7" fill="#3b3b3b"/>
<line x1="984" y1="581" x2="984" y2="613" stroke="#3b3b3b" stroke-width="6" stroke-linecap="round"/>
<circle cx="984" cy="613" r="7" fill="#3b3b3b"/>
<text x="853.0" y="618.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#3b3b3b" text-anchor="start" font-weight="normal">C1′</text>
<text x="996.0" y="618.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#3b3b3b" text-anchor="start" font-weight="normal">C1′</text>
<line x1="841" y1="641" x2="984" y2="641" stroke="#b3bcc9" stroke-width="1.5" stroke-dasharray="4 4"/>
<text x="912.5" y="658.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#5b6b7f" text-anchor="middle" font-weight="bold">C1′–C1′ ≈ 8.6 Å</text>
<text x="751.0" y="465.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#c9761b" text-anchor="middle" font-weight="bold">配对面：嘌呤 Hoogsteen 面</text>
<text x="30.0" y="706.0" font-family="Noto Sans CJK SC" font-size="12" fill="#7a8798" text-anchor="start" font-weight="normal">虚线 = 氢键（左端标签为嘌呤侧原子，右端为嘧啶侧原子）；黑点 = C1′；彩色边 = 嘌呤实际参与配对的面；示意图不按真实键长/投影比例</text>
</svg>

### 图 2　嘌呤 anti → syn 翻转：配对"面"的切换

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 980 480" width="980" height="480" style="max-width:100%;height:auto">
<rect x="0" y="0" width="980" height="480" fill="#ffffff"/>
<text x="250.0" y="42.0" font-family="Noto Sans CJK SC" font-size="18" fill="#1f3b57" text-anchor="middle" font-weight="bold">anti（χ ≈ −120°）</text>
<text x="250.0" y="68.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#5b6b7f" text-anchor="middle" font-weight="normal">六元环一侧朝向伙伴 → Watson–Crick 配对</text>
<polygon points="194.6,173.0 140.0,154.0 112.0,205.0 140.0,256.0 194.6,237.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="3" /><polygon points="250.0,141.0 194.6,173.0 194.6,237.0 250.0,269.0 305.4,237.0 305.4,173.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="3" /><line x1="194.6" y1="173" x2="194.6" y2="237" stroke="#3f6b9e" stroke-width="3"/><line x1="305.4" y1="173" x2="305.4" y2="237" stroke="#2f6fb3" stroke-width="20" opacity="0.16" stroke-linecap="round"/><line x1="305.4" y1="173" x2="305.4" y2="237" stroke="#2f6fb3" stroke-width="7" stroke-linecap="round"/><text x="232.0" y="213.0" font-family="Noto Sans CJK SC" font-size="24" fill="#23405f" text-anchor="middle" font-weight="bold">G/A</text>
<line x1="112" y1="205" x2="112" y2="267" stroke="#3b3b3b" stroke-width="6" stroke-linecap="round"/>
<circle cx="112" cy="267" r="7" fill="#3b3b3b"/>
<text x="112.0" y="293.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#3b3b3b" text-anchor="middle" font-weight="normal">C1′（糖苷键）</text>
<text x="250.0" y="356.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#2f6fb3" text-anchor="middle" font-weight="bold">WC 面：N1、N6/N2、O6</text>
<text x="324.0" y="186.0" font-family="Noto Sans CJK SC" font-size="12" fill="#2f6fb3" text-anchor="middle" font-weight="bold">N1</text>
<text x="700.0" y="42.0" font-family="Noto Sans CJK SC" font-size="18" fill="#1f3b57" text-anchor="middle" font-weight="bold">syn（χ ≈ +60°）</text>
<text x="700.0" y="68.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#5b6b7f" text-anchor="middle" font-weight="normal">五元环一侧朝向伙伴 → Hoogsteen 配对</text>
<polygon points="755.4,173.0 810.0,154.0 838.0,205.0 810.0,256.0 755.4,237.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="3" /><polygon points="700.0,141.0 644.6,173.0 644.6,237.0 700.0,269.0 755.4,237.0 755.4,173.0" fill="#e9f1fb" stroke="#3f6b9e" stroke-width="3" /><line x1="755.4" y1="173" x2="755.4" y2="237" stroke="#3f6b9e" stroke-width="3"/><polyline points="810,154 838,205 810,256" fill="none" stroke="#c9761b" stroke-width="20" opacity="0.16" stroke-linecap="round" stroke-linejoin="round"/><polyline points="810,154 838,205 810,256" fill="none" stroke="#c9761b" stroke-width="7" stroke-linecap="round" stroke-linejoin="round"/><text x="718.0" y="213.0" font-family="Noto Sans CJK SC" font-size="24" fill="#23405f" text-anchor="middle" font-weight="bold">G/A</text>
<line x1="838" y1="205" x2="838" y2="267" stroke="#3b3b3b" stroke-width="6" stroke-linecap="round"/>
<circle cx="838" cy="267" r="7" fill="#3b3b3b"/>
<text x="838.0" y="293.0" font-family="Noto Sans CJK SC" font-size="11.5" fill="#3b3b3b" text-anchor="middle" font-weight="normal">C1′（糖苷键）</text>
<text x="700.0" y="356.0" font-family="Noto Sans CJK SC" font-size="12.5" fill="#c9761b" text-anchor="middle" font-weight="bold">Hoogsteen 面：N7、O6</text>
<text x="792.0" y="161.0" font-family="Noto Sans CJK SC" font-size="12" fill="#c9761b" text-anchor="middle" font-weight="bold">N7</text>
<path d="M 352 372 C 430 430, 520 430, 600 372" fill="none" stroke="#8a94a3" stroke-width="2.5"/>
<polygon points="600,372 585,372 592,386" fill="#8a94a3"/>
<text x="476.0" y="452.0" font-family="Noto Sans CJK SC" font-size="13" fill="#5b6b7f" text-anchor="middle" font-weight="bold">嘌呤绕 N9–C1′ 糖苷键翻转 ≈180°（anti → syn）</text>
</svg>

---

## 五、两者最关键的区别（记忆版）

1. **换的是"面"，不是"键"**：A 用 N1 还是 N7 当受体；G 用 N1–H/N2–H 还是只用 O6/N7。
2. **换的是构象**：WC 是 anti/anti，Hoogsteen 是 syn/anti。这带来 C1′–C1′ 缩短、糖苷键夹角增大、碱基对偏向大沟。
3. **氢键数**：A·T 都是 2 条；G·C 由 3 条降为 2 条——这是 Hoogsteen G\*C 更不稳定、常以 C⁺ 出现的根本原因。
4. **稳定性与地位**：WC 是遗传信息的"标准读法"；Hoogsteen 是同一碱基对的一种高能几何异构，提供另一种可被识别/利用的表面。
5. **不是"同一条双链里两套配对并存"**：同一个碱基对在 WC 与 Hoogsteen 两种构象之间平衡；三链中是"WC 双链 + 第三股走 Hoogsteen 面"，不是双链内部同时存在两种配对。

---

## 六、在哪里会遇到 Hoogsteen 氢键

- **三链 DNA（H-DNA、TFO、PNA）**：第三股寡核苷酸嵌入大沟，与 WC 双链中嘌呤剩余的 Hoogsteen 面成键，形成 **T·A\*T**、**C⁺·G·C** 三碱基体；C⁺ 需要酸性条件（与 [[原稿/生物化学/上课笔记/核酸化学#三螺旋和四螺旋]] 一致）。
- **G-四链体**：四个 G 组成平面四分体，每个 G 的 N1–H、N2–H 分别向相邻 G 的 O6、N7 供氢（常统称 Hoogsteen 型氢键），由 K⁺/Na⁺ 稳定，见于端粒、启动子。
- **tRNA 与 RNA 三级结构**：存在 reverse Hoogsteen 配对（如 T54–A58、U8–A14）。
- **蛋白–DNA 复合物**：部分蛋白选择性稳定 Hoogsteen 构象，改变大沟的官能团展示，从而影响识别。
- **B-DNA 中的瞬态平衡**：CA、TA 等步尤其容易，损伤碱基、错配附近也更容易出现。

> ⚠️ 注意区分两个说法：
> - **Hoogsteen 氢键**：指利用嘌呤 Hoogsteen 面（N7/O6）形成的氢键——三链第三股就属于这种，此时**嘌呤仍是 anti**。
> - **Hoogsteen 配对**：指嘌呤翻成 **syn**、与一个嘧啶单独形成的完整配对（A\*T、G\*C⁺），如某些非标准双链结构或 B-DNA 瞬态。

---

## 七、自测

1. 写出 A\*T Hoogsteen 的两条氢键；它与 WC 的 A·T 相比，哪一个原子被替换了？
2. 为什么 G\*C Hoogsteen 只有 2 条氢键？为什么三链中的 C 需要质子化？
3. 三链第三股结合的是嘌呤的哪个面？此时嘌呤需要变成 syn 吗？
4. 用 C1′–C1′ 距离和糖苷键夹角解释：为什么 Hoogsteen 配对会让碱基对偏向大沟？

---

## 相关

- [[原稿/生物化学/上课笔记/核酸化学#双螺旋]]
- [[原稿/生物化学/上课笔记/核酸化学#三螺旋和四螺旋]]

---

## 参考

- Hoogsteen base pair（几何参数：C1′–C1′ ≈ 8.6 Å、糖苷键夹角 ≈ 80°），Wikipedia。
- 王镜岩等《生物化学》核酸章：三链、四链与碱基配对。
- Nikolova 等，Nature 2011：B-DNA 中瞬态 Hoogsteen 配对的 NMR 证据。
