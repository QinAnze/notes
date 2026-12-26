# 细胞中的常见碱基

> 相关笔记：[[细胞生物学/知识点/翻译]]、[[原稿/生物化学/知识点/基本类型]]、[[原稿/生物化学/知识点/糖分解]]

## 0. 一句话概括

核酸里的碱基只有两大类骨架：**嘌呤（purine，双环，9 个原子 4 个 N）** 与 **嘧啶（pyrimidine，单环，6 个原子 2 个 N）**。DNA 用 A、G、C、T，RNA 用 A、G、C、U；此外还有一批**氧化产物**（次黄嘌呤、黄嘌呤、尿酸）与**修饰碱基**（m⁶A、5mC、Ψ、D、I 等），它们决定配对、识别、稳定性与代谢命运。

---

## 1. 三个层次：碱基 → 核苷 → 核苷酸

```mermaid
flowchart LR
  B["碱基 base<br/>A G C T U"] -->|"N-糖苷键<br/>嘌呤 N9 / 嘧啶 N1"| N["核苷 nucleoside<br/>base + ribose/deoxyribose"]
  N -->|"5'-OH 磷酸化"| NT["核苷酸 nucleotide<br/>NMP → NDP → NTP"]
  NT -->|"3',5'-磷酸二酯键"| NA["核酸 DNA / RNA"]
  NT -->|"环化"| CAMP["cAMP / cGMP"]
  classDef b fill:#E8F1FB,stroke:#2F6FBF,color:#123B57
  classDef n fill:#FFF3E6,stroke:#B5651D,color:#5A3A12
  classDef t fill:#EAF7EF,stroke:#1E8449,color:#12492A
  class B b
  class N,NT n
  class NA,CAMP t
```

命名规则：

| 层次 | 嘌呤 | 嘧啶 |
|---|---|---|
| 碱基 | adenine、guanine | cytosine、thymine、uracil |
| 核苷（-osine / -idine） | adenosine、guanosine | cytidine、uridine、thymidine |
| 脱氧核苷 | deoxyadenosine | deoxycytidine、thymidine（本身即脱氧） |
| 核苷酸 | AMP/ADP/ATP、GMP… | CMP、UMP、dTMP |

【易错】thymidine 已是脱氧核苷，**没有"ribothymidine"作为常规单体**；RNA 中的 T 是转录后甲基化产物（ribothymidine，见 §5）。

---

## 2. 五种基本碱基总表

| 碱基 | 英文全名 | 缩写 | 类型 | 分子式 | 配对 | 存在 |
|---|---|---|---|---|---|---|
| 腺嘌呤 | adenine | A / Ade | 嘌呤 | C₅H₅N₅ | T（DNA）/ U（RNA） | DNA、RNA |
| 鸟嘌呤 | guanine | G / Gua | 嘌呤 | C₅H₅N₅O | C | DNA、RNA |
| 胞嘧啶 | cytosine | C / Cyt | 嘧啶 | C₄H₅N₃O | G | DNA、RNA |
| 胸腺嘧啶 | thymine | T / Thy | 嘧啶 | C₅H₆N₂O₂ | A | DNA |
| 尿嘧啶 | uracil | U / Ura | 嘧啶 | C₄H₄N₂O₂ | A | RNA |

**结构要点**：

- 嘌呤 = 嘧啶环 + 咪唑环稠合；编号 1–9，N9 连糖。
- 嘧啶编号 1–6，N1 连糖。
- T = **5-甲基尿嘧啶**；U 没有 5-甲基，这是 DNA/RNA 化学差异的关键之一。
- 碱基共轭双键强，紫外吸收峰在 **260 nm**；变性时增色（hyperchromic effect），这是 A260 定量与熔解曲线的基础。

---

## 3. 逐个碱基与 SMILES

### 3.1 腺嘌呤 adenine（A）

6-氨基嘌呤。DNA 与 RNA 共有；也是 ATP、cAMP、NAD⁺、FAD、SAM 的核心结构。

```smiles
Nc1ncnc2[nH]cnc12
```

- 配对：与 T 形成 **2 个氢键**（N1–H···O4、N6–H···O4 方向的供体/受体组合）。
- 修饰位点：N6 甲基化（m⁶A）、N1 甲基化（m¹A）。
- 脱氨产物：**次黄嘌呤**（见 §4）。

### 3.2 鸟嘌呤 guanine（G）

2-氨基-6-氧嘌呤。G ≡ C 三个氢键，是 GC 含量高 → Tm 高的化学基础。

```smiles
Nc1nc2[nH]cnc2c(=O)[nH]1
```

- 配对：与 C 形成 **3 个氢键**。
- 修饰位点：N7 甲基化（m⁷G，mRNA 帽子）、O6 甲基化（m⁶G，烷化剂损伤）。
- 氧化损伤：8-oxo-G（8-OHdG）是氧化应激标志物，会与 A 错配。

### 3.3 胞嘧啶 cytosine（C）

4-氨基-2-氧嘧啶。

```smiles
Nc1cc[nH]c(=O)n1
```

- 配对：与 G 形成 3 个氢键。
- 脱氨产物：**尿嘧啶**（C→U），由 **UNG** 碱基切除修复识别；若发生在 CpG 岛，就是 C→T 转换突变的来源。
- 修饰：5mC、5hmC、5fC、5caC（见 §5）。

### 3.4 胸腺嘧啶 thymine（T）

5-甲基尿嘧啶。

```smiles
Cc1c[nH]c(=O)[nH]c1=O
```

- 配对：与 A 形成 2 个氢键。
- 合成：dUMP 经 **thymidylate synthase** 甲基化（供体 5,10-亚甲基-THF）；这是 5-FU 的靶点。
- 紫外损伤：相邻 T 形成 **环丁烷嘧啶二聚体（CPD）** 与 6-4 光产物，是紫外线致突变的核心。

### 3.5 尿嘧啶 uracil（U）

RNA 特有（DNA 中只作为 C 脱氨的"错误"出现）。

```smiles
O=c1cc[nH]c(=O)[nH]1
```

- 配对：与 A 形成 2 个氢键。
- 为什么 DNA 用 T 不用 U：① T 的 5-甲基便于修复系统区分"合法 U"与"C 脱氨产生的 U"；② 5-甲基增加堆积作用与双螺旋稳定性。

---

## 4. 嘌呤的氧化产物：次黄嘌呤、黄嘌呤、尿酸

```mermaid
flowchart LR
  AMP["AMP / adenosine"] -->|"脱氨<br/>ADA / AMPDA"| IMP["IMP / inosine<br/>次黄嘌呤核苷"]
  GMP["GMP / guanosine"] -->|"脱氨"| XMP["XMP / xanthosine<br/>黄嘌呤核苷"]
  IMP -->|"NP（嘌呤核苷磷酸化酶）"| HX["hypoxanthine<br/>次黄嘌呤"]
  XMP -->|"NP"| XA["xanthine<br/>黄嘌呤"]
  HX -->|"xanthine oxidase<br/>XO，产 H2O2"| XA
  XA -->|"xanthine oxidase"| UA["uric acid<br/>尿酸"]
  classDef pur fill:#E8F1FB,stroke:#2F6FBF,color:#123B57
  classDef ox fill:#FDECEA,stroke:#C0392B,color:#6B1F16
  class AMP,GMP,IMP,XMP,HX,XA pur
  class UA ox
```

### 4.1 次黄嘌呤 hypoxanthine

腺嘌呤的 6-位脱氨产物（C6=O，保留 N1-H）。

```smiles
O=c1[nH]cnc2[nH]cnc12
```

- 对应的核苷叫 **inosine（I，肌苷）**，对应核苷酸 **IMP**，是嘌呤从头合成的第一个核苷酸。
- tRNA 反密码子第 1 位（摆动位）常为 **I**，可同时与 U/C/A 配对——"摆动假说"的化学基础，见 [[细胞生物学/知识点/翻译]]。
- 临床上测 **次黄嘌呤** 可反映缺血—再灌注时 ATP 降解程度。

### 4.2 黄嘌呤 xanthine

2,6-二氧嘌呤。

```smiles
O=c1[nH]c(=O)[nH]c2[nH]cnc12
```

- 次黄嘌呤氧化而来；也是咖啡因、茶碱、可可碱的母核（**甲基黄嘌呤**）。
- 溶解度低，是尿酸的前体；**别嘌醇（allopurinol）** 是次黄嘌呤的异构体，抑制黄嘌呤氧化酶，降低尿酸生成。

### 4.3 尿酸 uric acid

2,6,8-三氧嘌呤。

```smiles
O=c1[nH]c(=O)[nH]c2[nH]c(=O)[nH]c12
```

- 人是**尿酸酶（uricase）** 失活的动物，尿酸是嘌呤代谢的终产物；其他哺乳动物可继续分解为尿囊素。
- 血尿酸 > 420 μmol/L（男）或 > 360 μmol/L（女）为高尿酸血症；尿酸盐结晶沉积 → 痛风。
- 尿酸也是强抗氧化剂，血浆中约一半的抗氧化能力来自它——"低尿酸未必更好"。

### 4.4 咖啡因、茶碱、可可碱

| 化合物 | 结构 | 主要作用 |
|---|---|---|
| 咖啡因 caffeine | 1,3,7-三甲基黄嘌呤 | 拮抗腺苷 A₁/A₂A 受体 |
| 茶碱 theophylline | 1,3-二甲基黄嘌呤 | 抑制 PDE、舒张支气管 |
| 可可碱 theobromine | 3,7-二甲基黄嘌呤 | 温和利尿、扩张血管 |

```smiles
Cn1cnc2c1c(=O)n(C)c(=O)n2C
```

> 上面这条是咖啡因的 SMILES；把三个 N-甲基逐一去掉，就得到茶碱、可可碱与黄嘌呤。

---

## 5. 修饰碱基与稀有碱基

### 5.1 DNA 修饰

| 修饰 | 缩写 | 写入酶 | 擦除酶 | 功能 |
|---|---|---|---|---|
| 5-甲基胞嘧啶 | 5mC | DNMT1/3A/3B | TET | 基因沉默、印记、X 失活 |
| 5-羟甲基胞嘧啶 | 5hmC | TET1/2/3 | — | 去甲基化中间体，神经元富集 |
| 5-甲酰胞嘧啶 | 5fC | TET | TDG 修复 | 主动去甲基化 |
| 5-羧基胞嘧啶 | 5caC | TET | TDG 修复 | 主动去甲基化 |
| N6-甲基腺嘌呤 | m⁶A | METTL3/14 | FTO、ALKBH5 | RNA 为主，DNA 中少见 |

```smiles
Cc1cnc(=O)[nH]c1N
```

```smiles
OCc1cnc(=O)[nH]c1N
```

> 第一条是 5mC，第二条是 5hmC；差别只在 5-位是 CH₃ 还是 CH₂OH。

### 5.2 RNA 修饰

| 修饰 | 缩写 | 位置 | 意义 |
|---|---|---|---|
| N6-甲基腺苷 | m⁶A | mRNA、lncRNA 的 DRACH motif | 稳定性、剪接、翻译效率；肥胖与 FTO 相关 |
| 5-甲基胞苷 | m⁵C | tRNA、rRNA、mRNA | 稳定性、密码子识别 |
| 假尿苷 | Ψ | tRNA、rRNA、snRNA | C5-糖苷键异构体，增强结构刚性；mRNA 疫苗用 m¹Ψ |
| 二氢尿苷 | D | tRNA D 环 | 维持 L 形折叠 |
| 核糖胸苷 | rT | tRNA TΨC 环 | 与 m⁵C、Ψ 共同稳定 |
| 1-甲基腺苷 | m¹A | tRNA、rRNA | 影响翻译保真度 |
| 7-甲基鸟苷 | m⁷G | mRNA 5′ 帽子 | 帽结合蛋白识别、抗外切酶 |
| 肌苷 | I | tRNA 摆动位 | 与 U/C/A 均可配对 |

- **Ψ（pseudouridine）**：尿嘧啶的 C5 与核糖 C1′ 直接相连（C–C 糖苷键），不是 N1；这使碱基更"灵活"，能稳定 RNA 结构。
- **m¹Ψ**：N1-甲基假尿苷，是 SARS-CoV-2 mRNA 疫苗的关键修饰，可降低先天免疫激活、提高翻译效率。

### 5.3 黄嘌呤核苷与肌苷

- **inosine（I）** = 次黄嘌呤 + 核糖，是 **IMP** 的核苷形式。
- **xanthosine（X）** = 黄嘌呤 + 核糖，是 **XMP** 的核苷形式。
- 二者都不是常规核酸单体，而是代谢中间物。

---

## 6. 碱基配对与 Chargaff 法则

| 配对 | 氢键数 | 几何 |
|---|---|---|
| A = T | 2 | 标准 Watson-Crick |
| A = U | 2 | RNA 双链区 |
| G ≡ C | 3 | 标准 Watson-Crick |
| G ≡ U | 2 | RNA 摆动/非标准 |
| I = U/C/A | 2 | tRNA 摆动位 |

- **Chargaff 法则**：双链 DNA 中 $A = T$、$G = C$，因此 $(A+G) = (T+C)$。
- **GC 含量** 越高，双链越稳定、Tm 越高：$T_m \approx 2(A+T) + 4(G+C)$（短探针经验式，°C）。
- 碱基堆积力（π-π）对稳定性的贡献大于氢键；氢键主要提供**特异性**。
- 大沟/小沟的氢键供体-受体模式不同，是蛋白识别特定序列的化学基础。

---

## 7. 合成、补救与降解

```mermaid
flowchart LR
  subgraph DN["从头合成 de novo"]
    PRPP["PRPP"] --> IMP2["IMP（第一个嘌呤核苷酸）"]
    IMP2 --> AMP2["AMP"]
    IMP2 --> GMP2["GMP"]
    ORO["orotate"] --> UMP2["UMP"]
    UMP2 --> CTP2["CTP"]
    UMP2 -->|"TS + THF"| DTMP["dTMP"]
  end
  subgraph SV["补救 salvage"]
    HX2["hypoxanthine"] -->|"HGPRT"| IMP3["IMP"]
    G2["guanine"] -->|"HGPRT"| GMP3["GMP"]
    A2["adenine"] -->|"APRT"| AMP3["AMP"]
    T2["thymidine"] -->|"TK"| DTMP2["dTMP"]
  end
  classDef dn fill:#E8F1FB,stroke:#2F6FBF,color:#123B57
  classDef sv fill:#EAF7EF,stroke:#1E8449,color:#12492A
  class PRPP,IMP2,AMP2,GMP2,ORO,UMP2,CTP2,DTMP dn
  class HX2,G2,A2,T2,IMP3,GMP3,AMP3,DTMP2 sv
```

- **PRPP** 来自戊糖磷酸途径（见 [[原稿/生物化学/知识点/糖分解]]），是嘌呤与嘧啶合成的共同起点。
- 嘌呤从头合成在 **IMP** 分叉：AMP 需 GTP，GMP 需 ATP——互相"借能量"。
- 嘧啶从头合成先成 **UMP**（乳清酸为中间物），再转 CTP、dTMP。
- 补救途径比从头合成省能，**HGPRT** 缺陷 → Lesch-Nyhan 综合征；**APRT** 缺陷 → 2,8-二羟基腺嘌呤结石。
- 降解：嘌呤 → 次黄嘌呤 → 黄嘌呤 → **尿酸**；嘧啶 → C/U 走 β-丙氨酸，T 走 β-氨基异丁酸。

---

## 8. 临床与药物

| 药物/疾病 | 靶点 | 机制 |
|---|---|---|
| 别嘌醇 allopurinol | xanthine oxidase | 降低尿酸，治痛风 |
| 非布司他 febuxostat | xanthine oxidase | 非嘌呤类抑制剂 |
| 6-巯基嘌呤 6-MP | HGPRT 依赖活化 | 掺入 DNA，抗白血病/免疫抑制 |
| 硫唑嘌呤 azathioprine | 6-MP 前药 | 器官移植抗排异 |
| 5-氟尿嘧啶 5-FU | thymidylate synthase | 抑制 dTMP 合成 |
| 阿糖胞苷 Ara-C | DNA polymerase | 掺入 DNA 终止延伸 |
| 阿昔洛韦 acyclovir | 病毒胸苷激酶 | 鸟苷类似物，选择性活化 |
| Lesch-Nyhan | HGPRT 缺陷 | 高尿酸 + 自伤行为 + 舞蹈症 |
| ADA-SCID | adenosine deaminase | 脱氧腺苷堆积，淋巴细胞毒性 |
| 痛风 | 尿酸盐结晶 | NLRP3 炎症、关节痛 |

- **肿瘤化疗的共性**：嘌呤/嘧啶类似物多为**抗代谢物**，干扰核苷酸合成或掺入核酸。
- **A260/A280**：纯 DNA 约 1.8，纯 RNA 约 2.0；蛋白污染会降低比值。

---

## 9. 常见误区

1. **"T 只存在于 DNA"**：tRNA 中有核糖胸苷（rT），是转录后修饰产物。
2. **"U 只存在于 RNA"**：DNA 中可出现 U（C 脱氨），由 UNG 修复。
3. **"碱基就是核苷酸"**：碱基无糖无磷酸；核苷 = 碱基 + 糖；核苷酸 = 再加磷酸。
4. **"A-T 三个氢键"**：A=T 是 2 个，G≡C 是 3 个。
5. **"GC 含量高只因为氢键多"**：堆积力贡献更大，氢键主要决定特异性。
6. **"尿酸是废物"**：尿酸是强抗氧化剂，过低与神经退行性疾病相关。
7. **"次黄嘌呤是异常产物"**：它是 IMP 的碱基、tRNA 摆动位的 I，也是正常代谢中间物。
8. **"嘌呤和嘧啶都是双环"**：嘌呤双环，嘧啶单环。
9. **"5mC 是突变"**：它是正常的表观遗传标记；C→T 转换才是突变。
10. **"m⁶A 只存在于 DNA"**：m⁶A 在 mRNA 中最丰富，DNA 中也有但少见。
11. **"咖啡因是嘌呤碱基"**：它是甲基黄嘌呤，属黄嘌呤衍生物，不是核酸碱基。
12. **"SMILES 只有一种写法"**：同一分子可有多种合法 SMILES（互变异构、芳香/凯库勒式），需先用 RDKit 规范化再比较。

---

## 10. 一页速记

- **五个碱基**：A（C₅H₅N₅）、G（C₅H₅N₅O）、C（C₄H₅N₃O）、T（C₅H₆N₂O₂）、U（C₄H₄N₂O₂）。
- **配对**：A=T（2 键）、G≡C（3 键）；RNA 中 A=U。
- **层次**：base → nucleoside（+糖）→ nucleotide（+磷酸）→ 核酸。
- **氧化产物**：hypoxanthine → xanthine → uric acid（xanthine oxidase）。
- **修饰**：DNA 的 5mC/5hmC；RNA 的 m⁶A、m⁵C、Ψ、D、m⁷G、I。
- **临床**：痛风（尿酸）、Lesch-Nyhan（HGPRT）、ADA-SCID、5-FU/6-MP/Ara-C。
- **SMILES 记忆**：`Nc1ncnc2[nH]cnc12`（A）、`Nc1nc2[nH]cnc2c(=O)[nH]1`（G）、`Nc1cc[nH]c(=O)n1`（C）、`Cc1c[nH]c(=O)[nH]c1=O`（T）、`O=c1cc[nH]c(=O)[nH]1`（U）。
