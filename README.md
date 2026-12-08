# PRLR 胞外区 minibinder 候选序列及计算依据

[人 PRLR 胞外区 minibinder 设计方案](docs/PRLR-minibinder-design.md)

本包收录 24 个优先验证的 RFD4 设计。序列表和 FASTA 使用相同的唯一名称，例如 01_H2_PRLR_L176 表示综合排名第 1、hotspot 2、设计长度 176 aa。按此名称打开 designs 下的同名目录即可追溯原始结构和分数。所有结合与置信度指标来自计算；实验结合、亲和力和糖基化环境下的表现仍待测定。

## 序列来源与复折叠

设计以 3D48 的人 PRLR 胞外区为参考。H1 指定 W72、W139、Y99、H188，H2 指定 T137、W139、W72，H3 采用五个位点的并集（成熟链编号）。每组从 40 至 250 aa 逐长度从头设计。三个组的实验记录分别标出 29、11、22 条候选，构成此次排序的 62 条。排名仅针对这批预筛候选。

每个设计目录中的 RFD4_generated.cif 是生成阶段的原始模型，RFD4 清单记录 binder 为 A 链。每条序列随后单独与 PRLR 做 ESMFold2 二元复折叠。复折叠和 Rosetta 输入均以 A 链表示 PRLR、B 链表示 binder。PRLR 使用 3,098 条记录的 MSA，binder 使用单序列，无设计结构模板；3 个循环、50 个采样步、1 个样本、种子 0。本批有据可查的预测来源为 ESMFold2；项目中单列的 AlphaFold3 结果属于 BindCraft2 候选。

ESMFold2/prediction.cif 为原始复折叠坐标。metrics.json 含序列、链级 pLDDT 和 ipTM；pae.json 和 confidence.pt 保存预测置信度数据。prediction_10_15.txt 与对应 byres 文件提供双向和逐残基 ipSAE。排名使用两个 asym 方向中较小的 ipSAE；metrics.json 的 ipSAE_max_10_15 记录较大值。

## 界面分析与选择

Rosetta/ 内的 PDB 是实际评分输入，.sc 是原生 scorefile，.log 是逐结构日志。InterfaceAnalyzer 使用官方 C++ 2026.03（5e498f1409）、beta_nov16、A_B 界面，结合态及分离态均重打包，固定种子 20261109，PackStat 过采样 100，未做 FastRelax。参数见 prlr.flags，24 条评分汇总见 Rosetta_top24.csv。ΔG 单位为 REU，埋藏面积单位为 Å²。PLIP.xml 保存 A、B 链间的相互作用及对应残基。

ranking_62.csv 保留全部 62 个候选的指标及最终名次。按每项指标的有利方向排列，单项百分位为（严格较差数 + 0.5 × 其他并列数）/ 61。综合分为各百分位乘以权重之和，满分 100。界面最小 ipSAE、ipTM、binder 平均 pLDDT 分别占 30、15、5 分；100 × ΔG_sep/ΔSASA、Sc、PackStat 分别占 20、10、10 分；PLIP 热点覆盖率占 10 分。单位面积能量越低越有利，其他六项越高越有利。热点覆盖率为具有任一 PLIP 跨链接触的不同指定热点数除以该组指定热点总数。排序沿用原始筛选表的指标精度和既定名次。目测评级、N35/N80 距离均未参与综合分。两列距离以 Å 表示成熟链 Asn ND2 到最近 binder 重原子的距离。

## 复核路径

从 Excel 或 FASTA 选取一个 ID，在同名目录的 metrics.json 查验序列和置信度，在双向 ipSAE 表查验界面最小值，在 Rosetta 原生评分和 PLIP 报告查验界面质量与热点接触。在仓库根目录运行 `shasum -a 256 -c SHA256SUMS.txt` 可校验清单中的文件。
