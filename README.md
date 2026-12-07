# 合成基因电路与合成生物学（Collins / Elowitz / Leibler）

- 日期 / date: 2026-12-08 01:12 (Asia/Shanghai)
- 学科 / field: Chemistry（化学，合成生物学 / 生物工程化学交叉）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

合成生物学把基因调控网络当作可设计、可组装、可重构的工程系统：从启动子、阻遏子、报告基因等标准化生物元件出发，用定量模型预测线路动力学，再在活细胞中合成并验证。

2000 年两篇《Nature》论文被普遍视为该领域的奠基里程碑：

- Gardner、Cantor、Collins 在大肠杆菌中构建了合成双稳态基因开关（toggle switch）：两个可阻遏启动子构成互斥抑制网络，瞬态化学或热诱导即可在两个稳定状态间翻转，作为可寻址的细胞记忆单元。Gardner T.S., Cantor C.R., Collins J.J., “Construction of a genetic toggle switch in Escherichia coli”, Nature 403:339–342 (2000), DOI 10.1038/35002131（2000-01-20 发表）。
- Elowitz 与 Leibler 用三个不属于任何天然生物钟的转录阻遏子组成负反馈环（Repressilator），在大肠杆菌中产生自持的蛋白水平振荡，以绿色荧光蛋白作为单细胞状态读数。Elowitz M.B., Leibler S., “A synthetic oscillatory network of transcriptional regulators”, Nature 403:335–338 (2000), DOI 10.1038/35002125。

关键研究者与机构：

- James J. Collins：MIT Termeer Professor of Medical Engineering & Science 与生物工程教授；Harvard–MIT Health Sciences & Technology 教员；哈佛大学 Wyss Institute 创始教员；Broad Institute of MIT and Harvard 成员。曾获 Rhodes Scholarship、MacArthur “Genius” Award、NIH Director’s Pioneer Award，当选美国国家科学院、国家工程院、国家医学院三院院士。
- Michael Elowitz：加州理工学院（Caltech）生物与生物工程部教授；Howard Hughes Medical Institute Investigator。
- Stanislas Leibler：洛克菲勒大学 Gladys T. Perkin Professor（Laboratory of Living Matter）；普林斯顿高等研究院（Institute for Advanced Study, Princeton）教授。

该方向获 2023 年 Clarivate 引文桂冠奖（化学），授奖理由为 “For pioneering work on synthetic gene circuits, which launched the field of synthetic biology”。三人尚未获得诺贝尔奖。

## 待解命题

核心开放问题：在给定的生物元件库（启动子、阻遏子、报告基因、输入与输出接口）和可预期的动力学约束下，能否系统化地设计并合成出具有指定稳态、振荡、计数或逻辑功能的基因电路，并证明其在分子噪声与细胞分裂传代条件下的鲁棒性？

本仓库的 Lean 4 文件仅给出开放命题的形式化占位（candidateStatement : Prop := True），未给出针对上述生物学命题的严格数学定义，也未完成证明。

## 预期贡献

若该方向被进一步系统化与工程化，可能支撑：

- 工程微生物发酵生产化学品、药物前体与生物燃料；
- 环境与健康现场生物传感器、可编程诊断；
- 基因治疗与可编程细胞疗法；
- 生物计算与细胞内信息存储；
- 模块化元件标准化与可复用线路设计。

典型工艺链路：元件表征与动力学参数测定 — 线路数学建模 — 质粒/线路组装 — 底盘菌株转化 — 诱导表达与报告读数验证。

## 局限与风险

- 学科归属存在争议：合成生物学介于化学、生理学或医学与生物工程之间，诺贝尔奖可能归入生理学或医学或工程侧，化学奖归属并不确定。
- 证据强度：两篇 2000 年论文奠定范式，但现代合成生物学是多人、多机构的累积贡献，奖项名单与边界存在争议。
- 工程鲁棒性：体内线路受表达噪声、代谢负担、序列稳定性与环境适应性影响；跨物种、跨底盘移植的可靠性仍然有限。
- 生物安全与伦理：工程菌株的环境释放、双用途风险与监管框架仍需审慎评估。
- 本仓库不把上述内容表述为已证实的获奖结论；“有望获奖”仅是基于公开热度与影响力的选题判断。

## 关键资料 References

- Clarivate, “Clarivate Unveils Citation Laureates 2023 – Annual List of Researchers of Nobel Class”: https://clarivate.com/news/clarivate-unveils-citation-laureates-2023-annual-list-of-researchers-of-nobel-class/
- Gardner, Cantor, Collins, Nature 403:339–342 (2000): https://www.nature.com/articles/35002131
- Elowitz, Leibler, Nature 403:335–338 (2000): https://www.nature.com/articles/35002125
- Harvard–MIT HST, “James J. Collins named a Citation Laureate”: https://hst.mit.edu/news-events/james-j-collins-named-citation-laureate
- MIT Center for Microbiome Informatics & Therapeutics, James Collins profile: https://microbiome.mit.edu/team/james-collins/
- Chemistry World, “Nobel prize in chemistry 2026: predictions”: https://www.chemistryworld.com/podcasts/nobel-prize-in-chemistry-2026-predictions/4024287.article

## 仓库结构

- README.md：中文摘要。
- README.en.md：英文摘要，与中文章节逐条对齐。
- Topic.lean：Lean 4 开放命题占位（namespace NobelDaily）。
- lakefile.toml：Lean 项目配置，lean_lib 名为 NobelDaily。
- lean-toolchain：Lean 4 工具链版本。
- .gitignore：构建产物与缓存忽略规则。
- CHANGELOG.md：版本变更记录（中英双语）。

## 诚实边界

- “有望获奖”是基于公开热度、引文影响力与既有里程碑的选题判断，不构成获奖预测，也不代表原创科研成果。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 是开放目标，不代表已完成证明。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 许可 / License

Apache-2.0 License。
