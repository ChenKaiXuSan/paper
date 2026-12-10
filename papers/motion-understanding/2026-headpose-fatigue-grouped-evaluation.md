---
title: "Do Absolute Head-Pose Angles Help Fatigue Detection on Unseen Recordings and Drivers?"
authors: "Md Sharmon Hossain Arnob, Susmita Biswas Bristy, Judith N. Njoku, Diksha Shukla"
venue: "arXiv:2612.08255; WACV 2027 HOUR Workshop (作者声明已录用)"
year: 2026
reading_date: 2026-12-11
status: skimmed
tags:
  - driver-monitoring
  - head-pose
  - generalization
  - data-leakage
  - feature-importance
---

# Do Absolute Head-Pose Angles Help Fatigue Detection on Unseen Recordings and Drivers?

## 基本信息

- **作者：** Md Sharmon Hossain Arnob, Susmita Biswas Bristy, Judith N. Njoku, Diksha Shukla
- **会议/期刊：** arXiv:2612.08255; WACV 2027 HOUR Workshop (作者声明已录用)
- **年份：** 2026
- **首次提交：** 2026-12-04
- **阅读日期：** 2026-12-11
- **阅读状态：** `skimmed`
- **论文状态：** 预印本；作者原文和代码 README 声明 WACV 2027 HOUR Workshop 已录用，正式出版尚未核验
- **标签：** `driver-monitoring`、`head-pose`、`generalization`、`data-leakage`、`feature-importance`
- **论文：** https://arxiv.org/abs/2612.08255
- **代码：** https://github.com/msh-arnob/headpose-fatigue-grouped-evaluation
- **数据集：** [UTA-RLDD](https://sites.google.com/view/utarldd/home)；NTHU-DDD 为外部测试，本文使用的处理版已不可在线获取
- **项目主页：** 暂无（作者代码 README 列出项目页，本次直接访问失败）
- **价值类型：** Baseline / Related Work / Method Module
- **阅读优先级：** 高

## 一句话总结

在固定特征和分类器的情况下，按帧、视频与受试者划分对照，发现绝对头姿的随机帧增益并不能泛化到独立受试者。

## 研究问题与动机

同一视频的相邻帧高度相关，随机帧划分可能让分类器学习拍摄条件或身份而不是疲劳。本文分析 head pose 特征贡献对划分策略的依赖。

## 核心方法

MediaPipe Face Mesh 提取 EAR、MAR；六个面部点与通用 3D 脸模型经 PnP 得到 yaw/pitch/roll，内参由图像尺寸近似。比较七种非空特征组合；RF 100 trees，另测 DT、LR、Linear SVM、Bi-LSTM。对训练 impurity importance 与测试 permutation importance、六组独立划分、替代角度编码和身份探针进行比较。

## 数据集与评价指标

UTA-RLDD 原库 60 人、180 视频；实际 175 session、178 文件、609068 个有效帧（每五帧抽样）。低警觉与困倦合为一类，标签继承自视频。主 subject split 48 人训练、12 人测试；recording split 仍有 24 名测试司机在训练中出现。NTHU-DDD 外部处理版 65859 张有效图像，缺失原始文件名，不能作为标准 subject-level benchmark。主要指标 balanced accuracy（两类召回率均值），辅以 F1、召回与按受试者 bootstrap。

## 主要结果

| RF 特征 | 随机帧 BA | 视频独立 BA | 受试者独立 BA |
| --- | ---: | ---: | ---: |
| EAR + MAR | 54.46% | 50.52% | 53.35% |
| Head Pose only | 79.46% | 48.23% | 50.62% |
| Full Set | 88.12% | 47.22% | 50.70% |

Table 2：主 subject split 加头姿变化 -2.65 pp，95% bootstrap interval [-9.62, 4.32] pp；六个 subject splits 效应范围 -2.65 至 +2.65 pp。训练中 yaw/pitch/roll 的 impurity importance 高，但测试中打乱这些角度并未降低 BA。

## 优点

报告负结果与不同划分的对照，提供结果 CSV、notebook、依赖文件，且用测试置换重要性与身份探针补充分类指标。

## 局限

作者指出标签来自整段视频、时间戳与检测缺失信息未保留、Bi-LSTM 存在训练非确定性、外部处理数据缺少身份/场景信息；六组划分未覆盖重训练随机性。未测试标定后的相对头姿、角速度或点头频率。**推断：**不能把此负结果直接外推至视觉扫描、视野受限或临床步态。

## 个人评价

**推断：**结论应限定在所测绝对 Euler 特征与疲劳任务；置信区间包含零，不意味着头姿显著降低未知司机性能。录制文件不等同于 session，分片文件应额外按原始 session 分组。

## 与我的研究关联

**推断：**三视角头姿 + FiLM 应比较 RGB-only、绝对头姿、相对朝向、角速度/扫描频率及其融合，采用受试者独立的外层评价，内层调参，并检查 identity probe、held-out permutation importance 与条件分类性能。临床步态同样应避免同一患者的多段视频跨折。

## 后续阅读

优先 Sections 3.3、4.1、4.3、4.6–4.7 及 Appendices S6–S7；复现分组消融与身份探针。对照 Driver Behavior Under Traffic Complexity。
