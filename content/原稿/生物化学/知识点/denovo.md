# 嘌呤与嘧啶的从头合成

> 相关笔记：[[原稿/生物化学/知识点/base]]、[[原稿/生物化学/知识点/糖分解]]、[[细胞生物学/知识点/翻译]]

## 0. 一句话概括

两条路线都在**胞质**里搭环，但顺序相反：

- **嘌呤**：先把 **PRPP** 装上，再在磷酸核糖上"逐步搭"出双环，10 步到 **IMP**，再分叉成 AMP / GMP。
- **嘧啶**：先把 **氨甲酰磷酸 + 天冬氨酸** 做成六元环（乳清酸），**最后一步才装 PRPP**，6 步到 **UMP**，再变 CTP / dTMP。

两条路共享两个分子：**PRPP**（都从戊糖磷酸途径来）与 **Gln**（都提供氮）。全部反应式按 KEGG 反应条目核对，结构式由 RDKit 绘制。

读图约定：**R = 5-磷酸核糖基**（核糖-5-磷酸，C1′ 连碱基）。PRPP 之后不再重复画戊糖环，只画碱基部分；Gln、Glu、Gly、Asp、延胡索酸、CO₂ 都画结构式，ATP/ADP、THF、NAD⁺ 等辅因子用缩写。

---

## 1. 嘌呤从头合成：PRPP → IMP

### 1.1 十步反应式（结构 + 酶 + 辅因子）

![[原稿/生物化学/知识点/assets/purine-de-novo-scheme.png]]

> 图注：R = 5-磷酸核糖基；① 与 ④ 的 Gln→Glu、② 的 Gly、⑦ 的 Asp、⑧ 的延胡索酸、⑥ 的 CO₂ 均以结构表示；ATP/ADP 与 10-CHO-THF 用缩写。

### 1.2 逐步明细（人源酶）

| 步 | 反应 | 酶（人基因） | EC | 辅因子/能量 | 释放的小分子 |
|---|---|---|---|---|---|
| ① | PRPP + Gln → PRA | PPAT（GPAT） | 2.4.2.14 | [4Fe-4S] 簇 | Glu、PPi（随即水解） |
| ② | PRA + Gly + ATP → GAR | GARS（GART 的 N 端域） | 6.3.4.13 | ATP、Mg²⁺ | ADP、Pi |
| ③ | GAR + 10-CHO-THF → FGAR | GART（C 端域） | 2.1.2.2 | 10-甲酰-THF | THF |
| ④ | FGAR + Gln + ATP + H₂O → FGAM | PFAS（FGAMS） | 6.3.5.3 | ATP、[4Fe-4S] 簇 | ADP、Pi、Glu |
| ⑤ | FGAM + ATP → AIR | AIRS（GART 的中段域） | 6.3.3.1 | ATP、Mg²⁺ | ADP、Pi |
| ⑥ | AIR + CO₂ → CAIR | PAICS（AIR 羧化酶域） | 4.1.1.21 | CO₂（HCO₃⁻）、Mg²⁺ | — |
| ⑦ | CAIR + Asp + ATP → SAICAR | PAICS（SAICAR 合成酶域） | 6.3.2.6 | ATP、Asp | ADP、Pi |
| ⑧ | SAICAR → AICAR + 延胡索酸 | ADSL | 4.3.2.2 | — | 延胡索酸 |
| ⑨ | AICAR + 10-CHO-THF → FAICAR | ATIC（AICAR 转甲酰酶域） | 2.1.2.3 | 10-甲酰-THF | THF |
| ⑩ | FAICAR + H₂O → IMP | ATIC（IMP 环水解酶域） | 3.5.4.10 | H₂O | — |

> **人源酶是"多合一"的**：GART 一条肽链同时做 ②③⑤（GARS–AIRS–GART，位于 21q22.11，唐氏综合征区域）；PAICS 做 ⑥⑦；ATIC 做 ⑨⑩。细菌则常拆成独立蛋白，且部分菌用 PurT（甲酸 + ATP）替代 ③、用 PurK/PurE 经 N⁵-CAIR 完成 ⑥。**人没有 N⁵-CAIR 中间体**，答题时别混用。

### 1.3 分子式核对

分子式核对：

| 中间体 | 分子式 | 中间体 | 分子式 |
|---|---|---|---|
| PRPP | C₅H₁₃O₁₄P₃ | CAIR | C₉H₁₄N₃O₉P |
| PRA | C₅H₁₂NO₇P | SAICAR | C₁₃H₁₉N₄O₁₂P |
| GAR | C₇H₁₅N₂O₈P | AICAR | C₉H₁₅N₄O₈P |
| FGAR | C₈H₁₅N₂O₉P | FAICAR | C₁₀H₁₅N₄O₉P |
| FGAM | C₈H₁₆N₃O₈P | IMP | C₁₀H₁₃N₄O₈P |
| AIR | C₈H₁₄N₃O₇P | | |

反应式中可见的化学逻辑：

- 从 PRA 到 FGAM，取代基在核糖 C1′ 上"加长"：NH₂ → NH–CO–CH₂–NH₂ → NH–CO–CH₂–NH–CHO → NH–C(=NH)–CH₂–NH–CHO。
- AIR 起出现咪唑环；CAIR 只是多了 4-COOH；SAICAR 把 Asp 接在这个羧基上；切掉延胡索酸即 AICAR；再甲酰化、闭环成 IMP。

### 1.4 环原子的来源

| 原子 | 来源 | 原子 | 来源 |
|---|---|---|---|
| N1 | Asp | C6 | CO₂ |
| C2 | 甲酸（10-CHO-THF） | N7 | Gly |
| N3 | Gln 酰胺氮 | C8 | 甲酸（10-CHO-THF） |
| C4 | Gly | N9 | Gln 酰胺氮 |
| C5 | Gly | | |

记忆：**"Asp 给 N1，Gln 给 3 和 9，Gly 给 4、5、7，CO₂ 给 6，甲酸给 2 和 8。"**

### 1.5 能量账

| 项目 | 消耗 |
|---|---|
| ② GARS | 1 ATP |
| ④ PFAS | 1 ATP |
| ⑤ AIRS | 1 ATP |
| ⑦ SAICAR 合成酶 | 1 ATP |
| PRPP 合成（PRPS1/2） | 1 ATP → AMP + PPi（2 个高能键） |
| **合计到 IMP** | **6 个 ATP 当量** |

> 教材常说"嘌呤合成耗 6 ATP"，就是把这 4 个 ATP 与 PRPP 的 2 个高能键加在一起。

### 1.6 IMP 的分叉：AMP 与 GMP

![[原稿/生物化学/知识点/assets/imp-branch-scheme.png]]

> 图注：R = 5-磷酸核糖基；① 的 Asp、② 的延胡索酸、④ 的 Gln 画结构；GTP/GDP、NAD⁺、ATP 用缩写。

- **AMP**：IMP + Asp + **GTP** → 腺苷酸代琥珀酸 + GDP + Pi（ADSS）；再切延胡索酸释放 AMP（ADSL，与 ⑧ 同一酶）。
- **GMP**：IMP 先氧化成 XMP（IMPDH，NAD⁺ 为电子受体），再由 GMP 合成酶把 Gln 的酰胺氮接上，**ATP → AMP + PPi**（GMPS）。
- 能量互补：**AMP 支路用 GTP，GMP 支路用 ATP**——保证两条支路互相牵制、平衡输出。

---

## 2. 嘧啶从头合成：Gln → UMP

### 2.1 六步反应式（结构 + 酶 + 辅因子）

![[原稿/生物化学/知识点/assets/pyrimidine-de-novo-scheme.png]]

> 图注：① 的 Gln、CO₂ 与 ⑧ 的 Gln 画结构；② 的 Asp 画结构；ATP/ADP、PRPP、CoQ 用缩写。

### 2.2 逐步明细

| 步 | 反应 | 酶（人基因） | EC | 辅因子/能量 | 区室 |
|---|---|---|---|---|---|
| ① | Gln + HCO₃⁻ + 2 ATP + H₂O → 氨甲酰磷酸 + Glu + 2 ADP + Pi | CPS II（CAD 的 CPSase 域） | 6.3.5.5 | 2 ATP、Mg²⁺、变构 PRPP | 胞质 |
| ② | 氨甲酰磷酸 + Asp → 氨甲酰天冬氨酸 + Pi | ATC（CAD） | 2.1.3.2 | — | 胞质 |
| ③ | 氨甲酰天冬氨酸 → 二氢乳清酸 + H₂O | DHOase（CAD） | 3.5.2.3 | Zn²⁺ | 胞质 |
| ④ | 二氢乳清酸 + Q → 乳清酸 + QH₂ | DHODH | 1.3.5.2 | FMN、CoQ | **线粒体内膜外表面** |
| ⑤ | 乳清酸 + PRPP → OMP + PPi | OPRT（UMPS） | 2.4.2.10 | PRPP、Mg²⁺ | 胞质 |
| ⑥ | OMP → UMP + CO₂ | OMPDC（UMPS） | 4.1.1.23 | — | 胞质 |
| ⑦ | UMP + ATP → UDP；UDP + ATP → UTP | UMPK、NDPK | 2.7.4.14 等 | 2 ATP | 胞质 |
| ⑧ | UTP + Gln + ATP + H₂O → CTP + Glu + ADP + Pi | CTPS1/2 | 6.3.4.2 | ATP、Gln、GTP 激活 | 胞质 |
| ⑨ | dUMP + 5,10-CH₂-THF → dTMP + DHF | 胸苷酸合成酶 TYMS | 2.1.1.45 | 5,10-亚甲基-THF | 胞质 |

> **CAD 与 UMPS 都是多结构域蛋白**：CAD（2p23.3）一条链做 ①②③；UMPS（3q21.2）一条链做 ⑤⑥，且 OMP 在酶内"通道化"直接传给脱羧酶，不释放到溶液中。DHODH 是唯一膜结合、也是唯一不与其他步骤同域的一步。

### 2.3 分子式核对

| 中间体 | 分子式 | 中间体 | 分子式 |
|---|---|---|---|
| 氨甲酰磷酸 | CH₄NO₅P | OMP | C₁₀H₁₃N₂O₁₁P |
| 氨甲酰天冬氨酸 | C₅H₈N₂O₅ | UMP | C₉H₁₃N₂O₉P |
| 二氢乳清酸 | C₅H₆N₂O₄ | CTP | C₉H₁₆N₃O₁₄P₃ |
| 乳清酸 | C₅H₄N₂O₄ | | |

### 2.4 环原子的来源

| 原子 | 来源 |
|---|---|
| N1、C4、C5、C6 | Asp（整个天冬氨酸骨架） |
| C2 | CO₂（HCO₃⁻） |
| N3 | Gln 的酰胺氮 |

记忆：**"嘧啶环 = 天冬氨酸 + 氨甲酰磷酸，而氨甲酰的 C 来自 CO₂、N 来自 Gln。"**

### 2.5 能量账

| 项目 | 消耗 |
|---|---|
| ① CPS II | 2 ATP |
| ⑤ OPRT | 1 PRPP（折 2 个高能键） |
| ⑦ UMP → UTP | 2 ATP |
| ⑧ UTP → CTP | 1 ATP |
| **到 UMP** | **2 ATP + 1 PRPP** |
| **到 CTP** | **再加 3 ATP** |

---

## 3. 两条路线横向对照

| 维度 | 嘌呤 | 嘧啶 |
|---|---|---|
| PRPP 上场时机 | **第一步**（PRPP 是骨架） | **第五步**（乳清酸已成型） |
| 环的搭建 | 在核糖上逐步拼双环 | 先独立成六元环，再挂核糖 |
| 首个核苷酸 | IMP | UMP |
| 关键调控酶 | PPAT | CPS II |
| 反馈抑制 | AMP、GMP、IMP 抑制 PPAT | UTP 抑制 CPS II；CTP 抑制 CTPS |
| 反馈激活 | PRPP 激活 PPAT | PRPP 激活 CPS II |
| ATP 消耗 | 6 个当量 / IMP | 2 ATP + PRPP / UMP |
| 特征辅因子 | 10-CHO-THF（2 次）、Gln、Gly、Asp、CO₂ | Gln、Asp、CO₂、PRPP、CoQ |
| 特征中间体 | AIR、SAICAR、AICAR、FAICAR | 乳清酸、OMP |
| 区室 | 全部胞质 | 胞质 + DHODH（内膜） |
| 遗传病 | Lesch-Nyhan（补救）、ADSL 缺陷、ATIC 缺陷 | 遗传性乳清酸尿症（UMPS） |

---

## 4. 调控

| 酶 | 激活 | 抑制 |
|---|---|---|
| PRPP 合成酶（PRPS1/2） | — | ADP、AMP、GMP |
| PPAT（嘌呤限速） | PRPP | AMP、GMP、IMP |
| IMPDH | — | AMP、GMP |
| CPS II（嘧啶限速） | PRPP | UTP |
| CTP 合成酶 | GTP | CTP |

- **PRPP 是两个途径的共同"油门"**：PRPP 升高 → 嘌呤、嘧啶同时加速。
- **嘌呤与嘧啶互相平衡**：嘌呤过量时 IMP/GMP 抑制 PPAT，同时 GTP 激活 CTPS 促嘧啶；嘧啶过量时 UTP 抑制 CPS II。
- 增殖细胞中 CAD 受生长因子信号（MAPK/ERK、mTORC1–S6K1）磷酸化激活，嘧啶通量上调——这是抗代谢药的治疗窗口。

---

## 5. 临床与药物

### 5.1 遗传病

| 疾病 | 缺陷 | 表现 |
|---|---|---|
| Lesch-Nyhan 综合征 | HGPRT（补救途径） | 尿酸↑、自伤、舞蹈症；PRPP 堆积→从头合成加速 |
| PRPS1 超级活性 | PRPP 合成酶 | 高尿酸血症、痛风、耳聋 |
| APRT 缺陷 | 腺嘌呤磷酸核糖转移酶 | 2,8-二羟基腺嘌呤结石 |
| ADA 缺陷 | 腺苷脱氨酶 | 脱氧腺苷/dATP 堆积 → SCID |
| PNP 缺陷 | 嘌呤核苷磷酸化酶 | 脱氧鸟苷/dGTP 堆积 → 联合免疫缺陷 |
| ADSL 缺陷 | 腺苷酸代琥珀酸裂解酶 | SAICAR、S-Ado 堆积 → 癫痫、智力障碍 |
| ATIC 缺陷 | AICAR 转甲酰酶/IMP 环水解酶 | AICA-ribosiduria，ZMP 堆积 |
| 遗传性乳清酸尿症 I 型 | UMPS | 乳清酸↑、巨幼细胞贫血、生长迟缓；**无高氨** |
| 乳清酸尿症 II 型 | OMPDC 单独缺陷 | 类似但较轻 |

> **鉴别要点**：乳清酸升高 + 血氨正常 → UMPS 缺陷；乳清酸升高 + 血氨升高 → 尿素循环障碍（OTC 缺陷）。前者用尿苷治疗，后者限制蛋白 + 氮清除剂。

### 5.2 抗代谢药

| 药物 | 靶点 | 机制 |
|---|---|---|
| 甲氨蝶呤 MTX | DHFR | THF 耗竭 → ③⑨ 转甲酰反应与 TS 受阻；多聚谷氨酸形式还直接抑制 GART/ATIC |
| 5-氟尿嘧啶 5-FU | 胸苷酸合成酶 | FdUMP 形成三元复合体，阻断 dTMP |
| 6-巯基嘌呤 6-MP | HGPRT 活化 | 生成 thio-IMP，抑制 IMPDH 与 PPAT，并掺入核酸 |
| 霉酚酸酯 MMF | IMPDH | 选择性抑制淋巴细胞嘌呤合成 |
| 来氟米特 / 特立氟胺 | DHODH | 阻断嘧啶合成，抑制增殖 |
| 布喹那 brequinar | DHODH | 同上（研究/试验） |
| 阿糖胞苷 Ara-C | DNA 聚合酶 | 掺入 DNA 终止延伸 |
| 5-氮杂胞苷 | DNMT | 表观遗传药物，需先磷酸化为核苷酸 |

【易错】别嘌醇抑制黄嘌呤氧化酶，会减少 6-MP 清除 → 合用需减量；MTX 救援用亚叶酸钙（5-甲酰-THF）绕过 DHFR。

---

## 6. 常见误区

1. **"嘌呤先成环再加 PRPP"**：错，PRPP 第一步就上，环是在磷酸核糖上长出来的。
2. **"嘧啶合成不需要 PRPP"**：错，第五步 OPRT 必须用 PRPP。
3. **"嘌呤环的 N 全来自 Gln"**：只有 N3、N9 来自 Gln；N1 来自 Asp，N7 来自 Gly。
4. **"CO₂ 只参与嘧啶"**：嘌呤 C6 也来自 CO₂。
5. **"人嘌呤合成有 N⁵-CAIR"**：那是细菌 PurK 的路线；人 PAICS 直接羧化 AIR。
6. **"嘌呤合成耗 6 个 ATP 是精确数"**：是当量，含 PRPP 合成的 2 个高能键。
7. **"GMP 合成不耗 ATP"**：GMPS 消耗 ATP → AMP + PPi，等价 2 个高能键。
8. **"DHODH 在胞质"**：在线粒体内膜外表面，用 CoQ 作电子受体。
9. **"CTP 由 CMP 磷酸化而来"**：CTP 由 **UTP 氨基化**生成（CTPS）。
10. **"四氢叶酸与嘌呤合成无关"**：③⑨ 两步甲酰化都要 10-CHO-THF，这是 MTX 的靶点。
11. **"乳清酸尿症一定高氨"**：UMPS 缺陷血氨正常，高氨提示尿素循环障碍。
12. **"从头合成是唯一来源"**：脑、骨髓等高度依赖补救途径（HGPRT、APRT、TK）。

---

## 7. 一页速记

- **嘌呤**：PRPP → PRA → GAR → FGAR → FGAM → AIR → CAIR → SAICAR → AICAR → FAICAR → IMP；限速酶 PPAT；耗 6 ATP 当量。
- **环原子**：N1←Asp，C2/C8←甲酸，N3/N9←Gln，C4/C5/N7←Gly，C6←CO₂。
- **分叉**：IMP + Asp + GTP → AMP；IMP → XMP → GMP（Gln + ATP）。
- **嘧啶**：Gln + CO₂ + 2 ATP → 氨甲酰磷酸 → 氨甲酰天冬氨酸 → 二氢乳清酸 → 乳清酸 → OMP → UMP；限速酶 CPS II。
- **环原子**：N1/C4/C5/C6←Asp，C2←CO₂，N3←Gln。
- **后续**：UMP → UTP → CTP（CTPS，Gln + ATP）；dUMP → dTMP（TS，THF）。
- **调控**：PRPP 激活两条路；AMP/GMP 抑制 PPAT；UTP 抑制 CPS II；CTP 抑制 CTPS。
- **临床**：Lesch-Nyhan、ADA-SCID、乳清酸尿症、MTX/5-FU/6-MP/MMF/来氟米特。
