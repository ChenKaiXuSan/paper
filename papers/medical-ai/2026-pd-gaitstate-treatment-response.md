---
title: "Computer vision-derived gait-state tracking of acute treatment response in Parkinson’s disease: external and prospective validation"
authors: "Florian Lange, Gamze Adaçay, Philipp Köberle, Sai Snigdha Kodali, Ghadir Abbas, Benedikt Weigl, Chi Wang Ip, Muhammad Haseeb, Yann Cordes, Tobias Binder, Muthuraman Muthuraman, Jens Volkmann, Robert Peach, Martin M. Reich"
venue: "npj Parkinson's Disease 12, 279"
year: 2026
reading_date: 2026-12-12
status: skimmed
tags:
  - clinical-gait
  - parkinson
  - digital-biomarker
  - longitudinal
  - external-validation
  - wham
---

# Computer vision-derived gait-state tracking of acute treatment response in Parkinson’s disease: external and prospective validation

## 基本信息

- **作者：** Florian Lange, Gamze Adaçay, Philipp Köberle, Sai Snigdha Kodali, Ghadir Abbas, Benedikt Weigl, Chi Wang Ip, Muhammad Haseeb, Yann Cordes, Tobias Binder, Muthuraman Muthuraman, Jens Volkmann, Robert Peach, Martin M. Reich
- **会议/期刊：** npj Parkinson's Disease 12, 279 (2026)，正式开放获取论文
- **年份：** 2026；发表日期：2026-11-11
- **阅读日期：** 2026-12-12
- **阅读状态：** `skimmed`
- **标签：** `clinical-gait`, `parkinson`, `digital-biomarker`, `longitudinal`, `external-validation`, `wham`
- **论文：** https://doi.org/10.1038/s41531-026-01614-2
- **代码：** 暂无公开入口（作者声明合理请求可获取）
- **数据集：** https://neurips2025.care-pd.ca/ （外部 CARE-PD；本地原始视频不共享，下游分析数据可申请）
- **项目主页：** 暂无
- **价值类型：** Method Module / Baseline / Related Work
- **阅读优先级：** 极高（近期重要补读）

## 一句话总结

从配对治疗前后的人体三维运动中构建连续 PD-GaitState 评分，并以冻结模型在外部和前瞻性队列验证治疗响应方向。

## 研究问题与动机

离散临床步态评分及单一速度指标可能不能充分反映同一患者的短期治疗变化。作者将目标设为治疗敏感的连续运动状态，而非单纯疾病识别。

## 核心方法

- 本地普通单目视频经 WHAM 获得 SMPL pose、translation、shape；构建 168 个候选统计运动学特征，包括关节角速度、活动范围等。
- 以术后药物及 DBS 双 OFF 与双 ON 的配对患者作为训练信号，按标准化差异排序并剔除高度相关特征，保留 24 维；elastic-net logistic regression 最终有 23 个非零系数。
- 用 decision function 构成连续轴，固定训练集标准化参数得到 z-score。特征选择及调参均在嵌套患者分组交叉验证的训练折内部完成。
- 特征、缺失值处理、标准化及系数冻结后应用于外部及前瞻性数据；使用患者随机截距混合效应模型分析药物/DBS 变化。

## 数据集与评价指标

- 回顾性本地队列 66 人、409 runs；训练子集 53 人、119 runs。前瞻性 21 人、79 runs。
- CARE-PD 外部六队列 266 人、3591 walks；其中 110 人具有临床步态标签，DNE 97 人无相关临床/治疗标签，仅测试特征可计算性。外部输入为既有 SMPL 而非原始 RGB。
- 指标：治疗状态 AUROC、标准化响应均值（SRM）、UPDRS 步态项关联、患者内治疗效应、MDC。对比步速和 MDS-UPDRS III item 3.10。

## 主要结果

- 训练子集患者分组 CV AUROC 0.88。
- 配对治疗变化 SRM：内部 1.29 vs 临床评分 0.83；外部 0.92 vs 0.54。超过最小可检测变化（MDC）后不再有明确优势，不能把更高方向检出率当成更准确的个体治疗判断。
- 外部四个有步态评分的队列合并关联为每升高一分 UPDRS，PD-GaitState 降低 0.56 z（95% CI −0.83 至 −0.30，I²=55%）。
- 前瞻性混合效应模型：药物 +0.97 z（95% CI 0.63–1.31），DBS +0.70 z（0.37–1.03）。模型锁定前采集了 26 条记录；排除这些记录后，14 人、53 条仍得到同方向效应。

## 优点

- 用同一患者内的治疗对照减少个体静态差异，并冻结完整模型验证跨队列迁移。
- 将分类辨别力、连续响应性及测量误差分开，具有明确的临床验证价值。

## 局限

- 前瞻性仅 21 人，未预注册且无正式方案；临床评分未盲法，患者男性为主，缺人口亚组验证。
- 外部验证仅从 SMPL 开始，不能证明原始视频跨中心泛化；原始视频不公开，代码和下游数据需申请。
- 作者指出需专门重复测量验证和临床结局锚定。步速受单目尺度与轨迹影响。
- **推断：**PD 治疗敏感运动轴不能直接作为 ASD 诊断或手术疗效评分；不同疾病的病理运动机制不同。

## 个人评价

**推断：**强项是验证设计而非复杂模型。连续轴的可解释性仍需独立运动学和临床证据；方向检出不等于超出测量噪声的真实变化。

## 与我的研究关联

**推断：**ClinicalGated 可将分类扩展为连续运动表型，先以患者级训练折内特征选择、角速度/躯干/骨盆活动范围构建轻量模型，验证与 SVA、TPA 等指标的关系。若未来具备术前术后配对视频，再研究治疗响应、MDC 和最小临床重要差异；现有横断面数据不能替代纵向验证。与 CARE-PD 的跨中心设计比较时需区分 pose-only 外部验证和 RGB-to-score 全链路外部验证。

## 后续阅读

- Methods：Internal validation、External validation、Prospective validation；Results Fig. 4–5、Discussion。
- 参考仓库 CARE-PD、GenGait、Clinical gait collection，比较分类、严重度回归与患者内变化测量。
