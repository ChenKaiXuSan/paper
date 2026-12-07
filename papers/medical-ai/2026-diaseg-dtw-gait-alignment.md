---
title: "DiaSeg: Diagonal Segment Extraction from DTW Paths for Interpretable Gait Analysis"
authors: "Tresor Y. Koffi, Amel Hidouri, Corentin Legrand, Aurélie Bertaux"
venue: "arXiv:2609.24223"
year: 2026
reading_date: 2026-12-08
status: skimmed
tags:
  - clinical-gait
  - dtw
  - temporal-alignment
  - interpretability
---

# DiaSeg: Diagonal Segment Extraction from DTW Paths for Interpretable Gait Analysis

## 基本信息

- **作者：** Tresor Y. Koffi, Amel Hidouri, Corentin Legrand, Aurélie Bertaux
- **会议/期刊：** arXiv:2609.24223
- **年份：** 2026
- **发表/提交日期：** 2026-09-21（arXiv v1 PDF）；正式发表暂无核验
- **阅读日期：** 2026-12-08
- **阅读状态：** `skimmed`
- **标签：** `clinical-gait`、`dtw`、`temporal-alignment`、`interpretability`
- **论文：** https://arxiv.org/pdf/2609.24223
- **代码：** https://github.com/Tresor-Koffi/DiaSeg
- **数据集：** https://www.physionet.org/content/gaitdb/1.0.0/；https://physionet.org/content/gaitndd/1.0.0/；https://researchdata.bath.ac.uk/1425/
- **项目主页：** 暂无
- **价值类型：** Method Module / Baseline / Related Work
- **阅读优先级：** 高（方法参考，临床证据需谨慎）

## 一句话总结

从 DTW 对齐路径提取允许少量中断的对角线段，将全局距离转化为可定位时间协调变化的特征。

## 研究问题与动机

DTW 的单一距离无法展示何时发生节律或协调变化。论文尝试使用路径的局部结构进行无监督模式发现与健康/病理区分。

## 核心方法

输入为 z-score 标准化的步态时间序列。计算 DTW 后提取含有限非对角步的最长段，描述有效长度 L、中断次数、代价变化、时间位置与路径上下文；对段做聚类并按患者聚合分布统计。对角线是同步推进的几何表征，不自动等价于临床病因。论文选最大中断数 3 作为折中。

## 数据集与评价指标

Table 2 报告 91 人：GaitDB 15、GaitNDD 64（鞋内力传感器导出的跨步间隔）、BLISS 12（加速度，8 健康/4 病理），BLISS 官方库共 21 人，此处是论文报告子集。评价 silhouette、ARI、分类 Accuracy/F1；Table 7 为 segment-level 分层 5-fold CV，Table 10 为 12 人 LOO。论文数据声明误链儿童 Gait Maturation Database，已根据名称、人数及人群核对并改列真实 GaitDB 官网。

## 主要结果

Tables 5–10：GaitDB/GaitNDD K-means silhouette 0.337/0.329；GaitDB 二分类 segment-level Ward ARI 0.986，但 BLISS 对应 Ward ARI 0.169。BLISS 86,917 段，下采样平衡至 53,264；SVM segment Accuracy 69.3±0.3%，患者聚类 9/12（75%）。LOO 中局部段特征 SVM/LR/RF 均 11/12（91.7%）；全局最佳 RF 为 10/12（83.3%），联合 LR/RF 仍 11/12，SVM 为 10/12。不同层级和协议不可直接比较。

## 优点

不依赖深度网络即可生成局部可解释特征；提供段级和患者级两类分析，并使用有步态阶段标注的数据展示局部协调。官方代码仓库目录含 src、experiments、data、results，未实际运行。

## 局限

推断：分段随机交叉验证没有证明患者独立性，存在同人相关片段泄漏风险；配对 DTW 与患者聚合也需审计训练/测试边界。BLISS 仅 12 人，官网描述全库 21 人、地面步行与五类阶段，论文称跑台与七阶段，子集协议差异尚未澄清。GaitDB 官方旧页明确其为教学资源，不宜作临床验证依据。预印本、无 ASD 视频外部验证；截图入口访问失败，已用官方 PDF 文本表格核验。

## 个人评价

推断：91.7% 实际仅 11 人正确，不应理解为外部临床泛化或组合特征显著优于局部特征。最值得使用的是对齐路径的解释性，而非引用高分作为临床诊断证据。

## 与我的研究关联

推断：从 SAM 3D Body 获取躯干倾斜、头部及骨盆运动，按步态相位与训练集参考周期计算 DTW，提取分段持续时间、中断率，辅助 PhaseMix/ClinicalGated；参考模板和归一化必须在患者独立折内建立。比较普通 DTW、相位统计、DiaSeg 和联合模型，保留病理绝对幅度以免归一化抹去诊断信息。

## 后续阅读

优先读 Sec. 3、4.4–4.6、Tables 7–10；先审计作者代码中参考模板、特征标准化、患者划分及 BLISS 子集来源，再尝试在 ASD 患者数据上做 phase-specific evidence。

