# RNA 家族：除了 mRNA、tRNA、rRNA 还有什么

> **一句话**：真核细胞里的 RNA 种类远多于"三大 RNA"。除了 mRNA（编码）、tRNA（搬运氨基酸）、rRNA（构成核糖体），还有一大批**非编码 RNA（ncRNA）**，承担剪接、修饰、调控、防御、催化、传感等功能。
>
> 习惯上按长度分为 **小 ncRNA（<200 nt）** 与 **长 ncRNA（>200 nt）**，但 200 nt 只是约定，不是功能分界。

---

## 一、总览：按功能分类

| 类别 | 代表 RNA | 主要作用 |
|---|---|---|
| 编码 | mRNA | 翻译模板（少数 lncRNA 也能编码微肽） |
| 翻译机器/结构 | tRNA、rRNA、**7SL RNA（SRP）**、**Y RNA**、**vault RNA** | 翻译、转运、核糖核蛋白复合体骨架 |
| 加工/修饰向导 | **snRNA**（剪接体）、**snoRNA**（rRNA 修饰）、**RNase P RNA**、**RNase MRP RNA**、**端粒酶 RNA（TERC）** | 剪接、rRNA 加工与修饰、tRNA 5′ 成熟、端粒延伸模板 |
| 调控 | **miRNA**、**siRNA**、**piRNA**、**lncRNA**、**circRNA**、**eRNA**、**tsRNA/tRF** | 基因沉默、转录/剪接调控、染色质状态、海绵吸附 |
| 防御/免疫 | **crRNA**、**tracrRNA**、piRNA、细菌 sRNA | CRISPR 免疫、转座子沉默、抗病毒 |
| 编辑向导 | **gRNA**（锥虫线粒体）、CRISPR guide RNA | 引导碱基插入/删除或 Cas 定位 |
| 催化 | 核酶：group I/II 内含子、RNase P、锤头核酶、HDV 核酶、glmS 核酶 | 自剪接、切割 RNA、代谢物感应 |
| 传感 | **riboswitch**（细菌 mRNA 的 5′UTR） | 结合代谢物后改变表达 |
| 人工/工程 | shRNA、sgRNA、miRNA mimic/inhibitor、aptamer、mRNA 疫苗、saRNA、ASO | 实验工具、药物、诊断 |

---

## 二、小 ncRNA（<200 nt）

### 1. miRNA（微 RNA，19–25 nt）

- **加工**：RNA Pol II 转录出 pri-miRNA → 核内 **Drosha/DGCR8** 切成 pre-miRNA（约 70 nt 发夹）→ **Exportin-5** 出核 → 胞质 **Dicer** 切成 21–23 nt 双链 → 一条链装入 **AGO2**，形成 **RISC**。
- **作用方式**：miRNA 的 **种子区（第 2–8 位）** 与靶 mRNA 的 **3′UTR** 不完全互补配对，多数导致**翻译抑制 + mRNA 去腺苷酸化/降解**；完全互补时也可直接切割（更接近 siRNA）。
- **特点**：一个 miRNA 可调控数十到数百个靶基因；高度保守；参与发育时序、分化、增殖、凋亡、代谢。
- **疾病**：肿瘤中既有"促癌 miRNA"（oncomiR），也有抑癌 miRNA；血液/外泌体 miRNA 是常用生物标志物；药物方向包括 antagomir（抑制剂）与 miRNA mimic（模拟物）。

### 2. siRNA（小干扰 RNA，21–25 nt）

- **来源**：外源长双链 RNA、病毒复制中间体、转座子转录本；由 Dicer 加工。
- **作用**：与靶 mRNA **完全互补** → AGO2 切割 → 快速降解（经典 RNAi）。
- **用途**：实验室基因敲低（转染 siRNA）、抗病毒防御；与 miRNA 的核心区别是**来源、配对完全程度、靶标数量**。

### 3. piRNA（PIWI 相互作用 RNA，24–31 nt）

- **伙伴蛋白**：PIWI 亚家族（MILI、MIWI 等）。
- **场合**：生殖细胞、胚胎早期；**沉默转座子**（转录水平与转录后水平），维持基因组稳定。
- **扩增**：果蝇等存在"乒乓（ping-pong）"循环：初级 piRNA 切割前体 → 产生次级 piRNA，放大沉默信号。
- **相关**：rasiRNA（重复序列相关 siRNA）与 piRNA 通路有交叉。

### 4. tsRNA / tRF（tRNA 衍生小 RNA）

- tRNA 在应激（氧化、营养缺乏）下被切开：**tRNA 半分子（tiRNA，约 30–35 nt）** 与 **tRF（18–22 nt）**。
- 参与翻译调控、应激颗粒、基因沉默；也作为疾病标志物。

### 5. snoRNA（小核仁 RNA）

- 两类：**box C/D**（引导 rRNA 的 **2′-O-核糖甲基化**）与 **box H/ACA**（引导 **假尿苷化**）。
- 通过互补配对把修饰酶定位到 rRNA 特定位点；多数 snoRNA 由宿主基因的内含子产生。
- 部分 snoRNA 有独立功能（剪接、加工、应激），不只是"向导"。

### 6. snRNA（小核 RNA）

- **U1、U2、U4、U5、U6**：组成剪接体，识别 5′ 剪接位点、分支点、3′ 剪接位点；U6 与 U2 构成催化核心（剪接本质上是 RNA 催化的反应）。
- **U7**：参与组蛋白 mRNA 3′ 末端加工；**U11/U12**：次要剪接体（U12 型内含子）。
- 与 Sm/Lsm 蛋白结合成 snRNP。

### 7. 其他小 RNA

| RNA | 长度 | 功能 |
|---|---|---|
| **7SL RNA（SRP RNA）** | ~300 nt | 信号识别颗粒组分，识别信号肽，指导蛋白共翻译转运到内质网 |
| **RNase P RNA** | ~300–400 nt | 催化 tRNA 5′ 前导序列切割（经典核酶） |
| **RNase MRP RNA** | ~250–300 nt | 参与 rRNA 加工；突变导致软骨-毛发发育不全 |
| **端粒酶 RNA（TERC）** | ~450 nt | 端粒酶模板，决定端粒重复序列；也是 lncRNA |
| **Y RNA** | ~100 nt | 与 Ro60/La 结合，参与 RNA 质量控制、应激反应（也是自身抗原） |
| **vault RNA** | ~100 nt | vault 颗粒组分，功能尚不完全清楚 |
| **细菌 sRNA** | 50–250 nt | 常与 Hfq 结合，调控 mRNA 翻译/稳定性 |

---

## 三、长非编码 RNA（lncRNA，>200 nt）

### 分类（按基因组位置）
- **正义（sense）**、**反义（antisense）**、**内含子内（intronic）**、**基因间（intergenic/lincRNA）**、**增强子 RNA（eRNA）**、** divergent**。

### 五类作用模式（常一起出现）
1. **引导（guide）**：把蛋白复合物带到特定 DNA/RNA 位点；
2. **支架（scaffold）**：同时结合多个蛋白，组装复合物；
3. **诱饵（decoy）**：吸附转录因子/蛋白，阻断其作用；
4. **海绵（sponge）**：吸附 miRNA，解除其对靶基因的抑制；
5. **阻断（blocker）**：占位，阻止聚合酶/剪接因子结合。

此外还有**顺式（cis）**调控（如 XIST 只在自身 X 染色体上起作用）与**相分离**（如 NEAT1 形成旁斑）。

### 代表例子

| lncRNA | 作用 |
|---|---|
| **XIST**（~19 kb） | X 染色体失活：顺式包被整条 X，招募 PRC2，建立异染色质 |
| **HOTAIR** | 反式招募 PRC2 与 LSD1，影响 HOX 基因表达，与肿瘤转移相关 |
| **MALAT1**（~8 kb） | 核斑（nuclear speckle）定位，调控可变剪接与转录；肿瘤中高表达 |
| **NEAT1** | 旁斑（paraspeckle）的结构 RNA，参与应激与核内滞留 |
| **H19** | 印记基因，含 miRNA 结合位点，可作 miRNA 海绵 |
| **BACE1-AS** | 反义 RNA，稳定 BACE1 mRNA，与阿尔茨海默病相关 |
| **TERC** | 端粒酶 RNA 模板（兼具"结构 + 模板"功能） |

> 注意：部分被注释为 lncRNA 的转录本含小 ORF，能翻译出**微肽（micropeptide）**；"非编码"是功能注释，不是绝对结论。

### eRNA（增强子 RNA）
- 增强子被转录出的短命 RNA（常为双向、较不稳定）；
- 促进增强子–启动子接触、招募 Mediator/cohesin，增强目标基因转录。

---

## 四、环状 RNA（circRNA）

- **形成**：反向剪接（backsplicing），下游 5′ 剪接位点与上游 3′ 剪接位点连接，形成共价闭合环。
- **特点**：无 5′/3′ 末端，抗核酸外切酶，半衰期长；多由外显子组成，可在核或胞质。
- **功能**：
  - **miRNA 海绵**：如 CDR1as/ciRS-7 含 70 多个 miR-7 位点；
  - 蛋白支架/诱饵，影响转录、剪接；
  - 少数含 IRES 或 m6A 位点，可翻译；
  - 外泌体中的 circRNA 是潜在生物标志物（肿瘤、神经疾病）。
- **注意**：circRNA 属于 lncRNA 的一种**形态**（环形），不是并列的另一大类。

---

## 五、防御、编辑与催化相关的 RNA

- **CRISPR**：细菌/古菌的获得性免疫。**crRNA**（来自记忆的间隔序列）与 **tracrRNA** 互补，引导 Cas 蛋白识别并切割入侵核酸；工程上把两者融合为 **sgRNA**，用于基因编辑、碱基编辑与核酸检测（Cas12/Cas13 的附带切割）。
- **piRNA**：生殖细胞中的"转座子免疫"。
- **gRNA**：锥虫线粒体的 RNA 编辑向导（通过互补配对引导 U 的插入/删除）；在 CRISPR 语境中又泛指 guide RNA——**同名不同义**。
- **核酶（ribozyme）**：
  - group I / group II 内含子（自剪接）；
  - RNase P（tRNA 加工）；
  - 锤头核酶、发夹核酶、HDV 核酶（病毒/类病毒）；
  - glmS 核酶（被 GlcN6P 激活而自剪接，兼具传感与催化）。
  - **核糖体的肽基转移酶中心本质上是 RNA**——翻译催化的核心也是 RNA。
- **riboswitch**：细菌 mRNA 5′UTR 直接结合代谢物（TPP、FMN、腺嘌呤、SAM 等），改变终止子/翻译起始；是真核之外常见的 RNA 传感机制。

---

## 六、人工/工程化 RNA

| 名称 | 用途 |
|---|---|
| **shRNA** | 载体表达的发夹 RNA，经 Dicer 加工成 siRNA，实现长期敲低 |
| **siRNA / miRNA mimic / antagomir** | 基因沉默或解除沉默；已有 siRNA 药物（如 patisiran、inclisiran） |
| **sgRNA** | CRISPR-Cas9 引导 RNA |
| **ASO（反义寡核苷酸）** | 结合 mRNA，调控剪接或降解 |
| **aptamer（核酸适配体）** | SELEX 筛选出的"核酸抗体"，用于诊断、传感、药物 |
| **mRNA 疫苗 / saRNA** | 加帽、m1Ψ 修饰的 mRNA；自我扩增 RNA 可在细胞内复制 |
| **toehold switch / RNA 逻辑门** | 合成生物学中的 RNA 传感器与计算元件 |

---

## 七、最易混的几组概念

| 对比 | 区别 |
|---|---|
| **miRNA vs siRNA** | miRNA 内源、不完全配对、一个 miRNA 多靶标、主要抑制翻译；siRNA 常外源、完全配对、切割降解、靶标专一 |
| **miRNA vs piRNA** | miRNA 广泛表达、AGO 家族；piRNA 生殖细胞、PIWI 家族、沉默转座子 |
| **snRNA vs snoRNA** | snRNA 在剪接体（剪接）；snoRNA 在核仁（修饰 rRNA）。名字只差一个字母 |
| **circRNA vs lncRNA** | circRNA 是环形 lncRNA，按"形态"命名 |
| **lncRNA vs mRNA** | 以是否编码蛋白区分，但边界模糊（微肽、双功能 RNA） |
| **gRNA** | 锥虫 RNA 编辑向导 ≠ CRISPR guide RNA |
| **"非编码"** | 不等于"无功能"，也不等于"绝对不翻译" |

---

## 八、记忆框架

1. **按"谁在用"记**：核糖体（rRNA）、搬运（tRNA）、剪接体（snRNA）、修饰向导（snoRNA）、转运（7SL）、端粒（TERC）。
2. **按"怎么调控"记**：miRNA（抑制翻译）、siRNA（切割）、piRNA（沉默转座子）、lncRNA（引导/支架/诱饵/海绵/阻断）、circRNA（海绵/支架）、eRNA（增强转录）。
3. **按"防御与催化"记**：crRNA/tracrRNA（CRISPR）、核酶（自剪接/切割）、riboswitch（传感）。
4. **数量直觉**：按质量算 rRNA 最多；按**种类**算，ncRNA 远多于 mRNA。

---

## 九、自测

1. miRNA 与 siRNA 在来源、配对方式、结果上有哪些不同？
2. 为什么说"剪接和翻译催化本质上都是 RNA 在催化"？各举一个例子。
3. XIST 与 HOTAIR 的作用方式（顺式 vs 反式）有什么区别？
4. circRNA 为什么稳定？它常见的两种功能是什么？
5. piRNA 的"乒乓循环"解决了什么问题？

---

## 相关

- [[原稿/生物化学/上课笔记/核酸化学]]
- [[原稿/生物化学/知识点/组学]]
