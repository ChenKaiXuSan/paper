---
title: "Evidence-Aligned Benchmarking and Learning for Medical Video Language Models"
authors: "Zhongpai Gao, Anwesa Choudhuri, Meng Zheng, Benjamin Planche, Terrence Chen, Ziyan Wu"
venue: "arXiv:2611.34465"
year: 2026
reading_date: 2026-11-29
status: skimmed
tags:
  - medical-video
  - vlm
  - evidence-grounding
  - shortcut-learning
  - clinical-ai
---

# Evidence-Aligned Benchmarking and Learning for Medical Video Language Models

## 基本信息

- **作者：** Zhongpai Gao, Anwesa Choudhuri, Meng Zheng, Benjamin Planche, Terrence Chen, Ziyan Wu
- **会议/期刊：** arXiv 预印本（正式发表暂无核验）
- **年份：** 2026
- **首次提交：** 2026-11-25
- **阅读日期：** 2026-11-29
- **阅读状态：** `skimmed`
- **标签：** medical video, VLM, evidence grounding
- **论文：** https://arxiv.org/abs/2611.34465
- **代码：** 暂无
- **数据集：** 暂无独立下载入口核验；MedVidBench-v2 构成见作者项目页及论文 Appendix A
- **项目主页：** https://gaozhongpai.github.io/MedEvidU/
- **价值类型：** Method Module / Dataset / Related Work
- **阅读优先级：** 高

## 一句话总结

MedEvidU 从 benchmark、视频 token 与训练问题三个层面减少医疗视频语言模型的捷径，并通过未见医院和盲切时间窗口检验证据定位。

## 研究问题与动机

高问答准确率不保证模型实际使用视频。作者发现某些问题可以靠时间位置、候选答案或多数类别作答；常见视频编码器又将相邻帧混合，削弱特定帧的定位能力。重复训练已记住的问题也可能降低强化学习信号。

## 核心方法

- MedVidBench-v2：通过无视频作答审计 prompt 与 metric，采用完整类别选项、类别平衡指标，分别统计事件存在与定位；从完整视频盲切时间窗口，构造未见医院测试。
- Query-slot (QS)：当问题指定某帧，避免它与相邻帧共享视觉 token；同一 slot 中有两个查询帧时拆分。
- Label-matched question resampling (LQR)：从训练录像中构造未见问题，保持任务、数据源及关键标签分布；77,261 条问题中 41% 为未见问题。
- 以冻结视觉 encoder 的 Qwen3.5-4B 为主；先两轮 SFT，再用 QS/LQR 进行第三轮 SFT，继以 DAPO RL；SFT baseline 同为三轮监督训练。奖励采用经审计的任务指标。

## 数据集与评价指标

- MedVidBench-v2：18 个手术与临床视频数据集、34 项任务、2,676 条 recording；77,261 训练、8,454 验证、16,361 测试问题，headline 15,101 条，blind-window 8,292 条；四组 unseen-hospital suites。问题数不是患者数；按 recording 划分不等于确认患者独立。
- Temporal localization 用 F1@tIoU 0.5；spatial grounding 用 box mIoU；另有 accuracy、set F1、class-balanced accuracy 和 caption 评价。
- 来源：原文 Sections 3–5、作者项目页。新 benchmark 下载链接本次暂无独立核验。

## 主要结果

| 指标（原表 ×100） | 4B SFT | +QS/LQR | +RL |
| --- | ---: | ---: | ---: |
| Spatial grounding IoU | 30.4 | 42.0 | 44.4 |
| PhaKIR 未见医院 grounding | 33.9 | 72.2 | 72.5 |
| Blind-window event presence accuracy | 81.2 | 82.7 | 86.7 |
| Blind-window localization F1 | 49.6 | 50.3 | 57.7 |

- 4B 完整方法的空间定位 44.4 高于 27B SFT 的 42.7；但 27B 完整方法达 53.9，不应泛称小模型优于大模型。
- MultiBypass140 仅依据片段在录像中位置即可正确预测 37% 手术阶段问题，多数类别基线为 7%。
- Choice accuracy 从 70.4 到 70.1，并非所有指标都改善；来源：Table 3、作者项目页。

## 优点

- 将无视频基线、事件存在和定位分开评价，有助于识别标签与裁剪捷径。
- 使用未见医院及盲切窗口；同等 SFT 轮数对照更具解释性。
- 同时验证特定帧输入与重新采样，而非仅扩大模型。

## 局限

- 作者指出 QS 目前适用于问题明确指定帧的场景；隐式时间定位及临床报告配对仍为未来工作。
- **推断：**主要证据来自手术/临床操作视频，未证明 ASD 步态诊断、专家解释或患者级泛化有效。独立代码、权重与 benchmark 下载本次未核验。
- 预印本；作者来自 United Imaging Intelligence，不能据此推定利益冲突。

## 个人评价

**推断：**最值得复用的是无视频/无目标区域审计及盲切验证，而不是先训练大型 VLM。ClinicalGated 的 ROI attention 如果不经过独立证据验证，仍可能与医生关注区域无关。

## 与我的研究关联

**推断：**在 ASD 视频上保留 patient-disjoint split，设置 no-video、background-only、phase-only、ROI-mask、时间打乱以及患者级标签先验对照；按完整试次盲切窗口而非仅筛选典型步态片段，分别评价异常区域存在、类别与定位。医生只有 clip-level ROI 标签时不宣称 frame-level 定位准确。若未来补充事件时间戳，可使用 QS 或独立帧 tokens 检测证据与预测的时间对应。对比直接 RGB/pose 分类与 evidence-grounded VLM 报告，保留拒答及不确定性。

## 后续阅读

- Sections 3.2、4.1–4.3、Table 3、Appendix A。
- MedGRPO 与 DrGait（已归档临床步态证据工具路线）。
- 先构建无视频/背景/时间捷径基线，后考虑 evidence-grounded 多任务训练。
- 官方原文：https://arxiv.org/abs/2611.34465 ；作者项目：https://gaozhongpai.github.io/MedEvidU/
