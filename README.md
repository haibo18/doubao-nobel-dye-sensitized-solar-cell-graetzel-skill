# 染料敏化太阳能电池（DSSC / Grätzel 电池）：介孔半导体—染料界面光生电荷转移与第三代光伏（Michael Grätzel）

- 日期 / date: 2026-12-09 12:10 (Asia/Shanghai)
- 学科 / field: Chemistry（化学，物理化学 / 能源材料与界面光化学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

本课题以染料敏化太阳能电池（dye-sensitized solar cell, DSSC，又称 Grätzel 电池）为主线：用一层由纳米级二氧化钛（TiO₂）颗粒构成的介孔宽禁带半导体薄膜，其表面吸附单层电荷转移染料分子，以染料作为吸光单元；光子激发染料后，电子从染料激发态注入半导体导带，经介孔网络输运至外电路，氧化态染料再由电解质（碘化物/三碘化物或钴络合物等氧化还原对）再生。该体系把「吸光」与「载流子输运」在空间上分离，模拟自然光合作用的初级光化学过程，被视为第三代光伏的代表性路线之一。

里程碑论文：**O'Regan, B., & Grätzel, M. (1991).** *A low-cost, high-efficiency solar cell based on dye-sensitized colloidal TiO₂ films.* 《Nature》353: 737–740，DOI 10.1038/353737a0（1991-10-24，瑞士洛桑联邦理工学院物理化学研究所）。该器件为约 10 µm 厚、由纳米级 TiO₂ 颗粒组成的光学透明膜，表面包覆单层电荷转移染料；凭借高比表面积与理想染料光谱，器件采集约 46% 的入射太阳能量通量，入射光子到电流的转换效率超过 80%；在模拟太阳光下总光—电转换效率为 7.1–7.9%，在漫射日光下达 12%。该 1991 年论文截至 2021 年 Web of Science 口径被引约 2.3 万次，按 Nature 2014 年的分析，位列全科学领域历史被引前 100 篇论文之一。

需要区分：钙钛矿太阳能电池作为另一光伏路线已在本索引中单独收录。二者体系不同——钙钛矿吸光层本身就是光活性半导体，而 DSSC 由宽禁带介孔半导体承载、以染料敏化；Grätzel 团队的介观设计概念后来也催生了钙钛矿光伏的发展。本课题聚焦染料敏化体系本身，不与已收录的钙钛矿电池条目重复。

**核心人物（截至本轮调研尚未获诺贝尔化学奖）：**

- **Michael Grätzel（米夏埃尔·格雷策尔，1944 年生于德国，瑞士国籍）**：物理化学家。1968 年于柏林自由大学获化学硕士，1971 年于柏林工业大学获物理化学博士，1972–1974 年在美国圣母大学做博士后；1977 年起任洛桑联邦理工学院（EPFL）物理化学教授，1981 年起任界面与光子学实验室（Laboratory of Photonics and Interfaces）主任，1983–1985、1991–1993 年两度兼任化学系主任；2017 年起兼任德国斯图加特马普固体研究所外部科学成员。他开创了介观系统中能量与电荷转移反应研究及其在太阳能发电与燃料转化中的应用，被称为「染料敏化太阳能电池之父」。学术荣誉与学会当选包括：2014 年当选德国国家科学院（Leopoldina）化学部会员，2021 年当选中国科学院外籍院士，英国皇家学会 Fellow，瑞士工程科学院院士，2016 年当选美国国家发明家学院会员，2012 年当选欧洲科学院院士。

代表性荣誉（核实到的公开记录）：2007 年 Harvey Prize（以色列理工学院）；2009 年 Balzan Prize 与 Thomson Reuters 引文桂冠；2010 年 Millennium Technology Grand Prize（芬兰技术学院千年技术大奖）；2011 年 Paul Karrer 金质奖章；2012 年 Albert Einstein 世界科学奖；2014 年 Eric and Sheila Samson 以色列总理替代燃料交通创新奖；2015 年 King Faisal 国际科学奖；2017 年 Global Energy Prize；2018 年德国化学会 August Wilhelm von Hofmann 纪念奖章；2020 年 Diels–Planck 奖章；另获 Marcel Benoist 奖、BBVA 知识前沿奖、Rank 光电子学奖、英国皇家学会 Faraday 奖章等。

后续效率进展：**Mathew, S., Yella, A., Gao, P., Humphry-Baker, R., Nazeeruddin, M. K., & Grätzel, M. (2014).** *Dye-sensitized solar cells with 13% efficiency achieved through the molecular engineering of porphyrin sensitizers.* 《Nature Chemistry》，DOI 10.1038/nchem.1861，通过卟啉类敏化剂分子工程把 DSSC 效率推进到约 13%。

## 待解命题

本仓库记录的开放目标不是复述既有实验结论，而是把 DSSC 界面光生电荷转移与器件性能中的条件关系形式化为待核验命题：

1. **界面电荷注入与复合竞争**：在给定染料—半导体能级匹配、电解质组成与膜厚条件下，激发态电子注入导带、染料再生与界面/体相复合之间的竞争条件如何界定；在何种能级排列与动力学时间尺度内，光生电荷可被有效收集而不被复合损耗。
2. **器件效率与稳定性边界**：在给定敏化剂、介孔膜比表面积、氧化还原电解质与封装条件下，光电转换效率、长期稳定性与弱光/室内光响应之间的权衡如何量化；不同电解质（碘化物体系 vs 钴络合物体系）在效率、挥发性与稳定性上的适用边界。
3. 仓库内 Topic.lean 仅以 stub 形式记录上述命题，证明目标以 sorry 标记，未完成证明。

## 预期贡献

- 理论层面：为介孔半导体—染料—电解质三相界面的光化学电子转移、能级匹配与复合动力学提供可分析的方法学框架，支撑对不同敏化剂与器件结构在转换效率、稳定性上的比较判断。
- 应用层面：DSSC 可做成轻量、透明、柔性器件，在弱光与室内光下仍有响应，适用于便携电子电源、建筑光伏一体化（BIPV）、彩色透明幕墙与分布式光伏；其介观设计概念还延伸至太阳燃料（光解水产氢、CO₂ 还原）等光电化学体系。
- 生产工艺（材料化学视角）：介孔 TiO₂ 膜由 TiO₂ 纳米颗粒浆料刮涂/丝网印刷或旋涂成膜后烧结去除有机粘合剂；染料经浸涂吸附于膜表面；夹层结构注入氧化还原电解质，对电极镀铂催化；最后封装。该路线以中低纯度材料与低温溶液工艺为特点，不依赖高真空外延生长。
- 形式化层面：若后续在 Lean 4 / Mathlib 中对注入—再生—复合的条件关系、或效率—稳定性边界给出严格陈述与证明，可作为界面光化学与能源材料命题形式化的示范案例。

## 局限与风险

- 选题性质：「有望获奖」是基于公开研究热度、引文影响力与既有里程碑（长期高被引、多个国际学术荣誉与学会当选、千年技术大奖、方法被广泛采用并催生钙钛矿光伏等）的判断，不构成获奖预测，也不代表本仓库拥有原创科研成果。
- 证据边界：器件效率、稳定性与弱光响应依赖敏化剂结构、TiO₂ 膜形貌、电解质组成、对电极与封装工艺；单一文献或小试结果向产业化、长寿命与多气候场景外推存在边界。本课题记录的是研究主线与待核验命题，不等同于对任一具体器件或商业产品性能作出实证判断。
- 方法争议：氧化还原电解质体系、敏化剂设计、固态电解质替代与长期光稳定性在文献中仍在演进；本仓库不把任一方案表述为已被证明的最优路线。
- 重叠与避让：2019 年化学奖授予 Goodenough、Whittingham、Yoshino（锂离子电池）；2025 年化学奖授予 Kitagawa、Robson、Yaghi（金属—有机框架）；2026 年化学奖授予 Kagan、Soai（不对称有机合成中的非线性效应与自催化）；2024 年化学奖授予 Baker、Hassabis、Jumper（蛋白设计与结构预测）；2023 年化学奖为量子点；2022 年为点击化学与生物正交化学；2021 年为有机催化；2020 年为 CRISPR 基因编辑。以上均为已获奖方向，本课题避让。本课题聚焦染料敏化界面光化学，与已收录的钙钛矿电池、人工光合/光催化、电池储能化学等仓库在问题设定上相区别。
- 工具链边界：云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。

## 关键资料 References

1. O'Regan, B., & Grätzel, M. (1991). *A low-cost, high-efficiency solar cell based on dye-sensitized colloidal TiO₂ films.* Nature 353: 737–740（DOI 10.1038/353737a0）。 — https://www.nature.com/articles/353737a0
2. Mathew, S., Yella, A., Gao, P., Humphry-Baker, R., Nazeeruddin, M. K., & Grätzel, M. (2014). *Dye-sensitized solar cells with 13% efficiency achieved through the molecular engineering of porphyrin sensitizers.* Nature Chemistry（DOI 10.1038/nchem.1861）。 — https://www.nature.com/articles/nchem.1861
3. EPFL 人物主页：Michael Graetzel（介观注入式太阳能电池、光生燃料与电池研究方向概述）。 — https://people.epfl.ch/michael.graetzel
4. Royal Society: Professor Michael Graetzel FRS（会士身份、研究方向与荣誉清单）。 — https://www.royalsociety.org/people/michael-graetzel-35818/
5. King Faisal Prize: Professor Michael Grätzel（2015 King Faisal 国际科学奖及学术简历）。 — https://kingfaisalprize.org/en/professor-michael-gratzel-switzerland/
6. Millennium Technology Prize: Powering Earth with the energy of the sun（2010 千年技术大奖与 1991 里程碑论文被引记录）。 — https://millenniumprize.org/news-articles/news/powering-earth-with-the-energy-of-the-sun/
7. Leopoldina: Michael Grätzel 入会与荣誉公告（2014 年化学部会员、2015 King Faisal 奖、2018 Hofmann 纪念奖章等）。 — https://www.leopoldina.org/newsroom/nachrichten/detail/michael-graetzel-in-orden-pour-le-merite-aufgenommen
8. 中国科学院学部：外籍院士名单与简介——米夏埃尔·格雷策尔（2021 年当选外籍院士、教育与任职经历）。 — https://casad.cas.cn/ysxx2022/wjys/202201/t20220126_4823687.html
9. EPFL LPI: Grätzel 研究成就与社会经济影响综述（1991 论文被引、介观电池与太阳燃料方向），2021 年 6 月 PDF。 — https://www.epfl.ch/labs/lpi/wp-content/uploads/2021/06/M_Grtzel-research-achievements-and-their-social-economic-impact-June-2021.pdf
10. NobelPrize.org: All Nobel Prizes in Chemistry（已获奖名单核对，避让 2019 锂电、2025 MOF、2026 Kagan/Soai 等）。 — https://www.nobelprize.org/prizes/chemistry/all-nobel-prizes-in-chemistry/

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：英文摘要，与中文章节逐条对齐。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily；candidateStatement 与 theorem candidate，sorry 为开放目标）。
- lakefile.toml：Lake 项目配置，defaultTargets 与 lean_lib 名为 NobelDaily。
- lean-toolchain：固定工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略 .lake 构建目录、olean/ilean 中间文件与 lake-manifest.json。
- CHANGELOG.md：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档采用 Apache-2.0 许可；References 节所列著作与论文版权归原作者与出版方所有。
