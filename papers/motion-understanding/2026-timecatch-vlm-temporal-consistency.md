---
title: "What's the Catch? Evaluating Temporal Consistency in Vision-Language Models"
authors: "Marek Hradil, Danae Sánchez Villegas"
venue: "arXiv:2608.23474 [cs.CL]"
year: 2026
reading_date: 2026-12-06
status: skimmed
tags:
  - motion-understanding
  - vlm
  - temporal-reasoning
  - benchmark
  - shortcut-learning
---

# What's the Catch? Evaluating Temporal Consistency in Vision-Language Models

## 基本信息

- **作者：** Marek Hradil, Danae Sánchez Villegas
- **会议/期刊：** arXiv:2608.23474 [cs.CL]（预印本，正式录用暂无核验）
- **首次提交：** 2026-08-24
- **年份：** 2026
- **阅读日期：** 2026-12-06
- **阅读状态：** `skimmed`
- **标签：** `motion-understanding`、`vlm`、`temporal-reasoning`、`benchmark`、`shortcut-learning`
- **论文：** https://arxiv.org/abs/2608.23474
- **代码：** https://github.com/marek-hradil/timecatch/blob/main/README.md （公开实验脚本说明；原始数据需自行获取）
- **数据集：** [MTL-AQA](https://github.com/ParitoshParmar/MTL-AQA)；[DriveLM](https://github.com/OpenDriveLab/DriveLM)；另使用 CLEVRER、CRAFT，TimeCatch 数据准备见官方代码 README
- **项目主页：** 暂无
- **价值类型：** Dataset / Baseline / Related Work
- **阅读优先级：** 高

## 一句话总结

TimeCatch 通过仅打乱相邻帧的次序与单帧噪声对照，检验 VLM 的时序推理能力，发现视觉异常检测能力不能替代时间关系理解。

## 研究问题与动机

视频 QA 的高分可能来自少量静态帧或文本捷径。作者希望在视觉内容不变的条件下，单独检验模型是否察觉不合理的时间顺序。

## 核心方法

- Temporal anomaly：交换一对相邻图像，输出二分类是否异常或交换位置索引。
- Frame-level anomaly：以高斯噪声替换一帧，作为无需跨帧推理的对照。
- 使用 LPIPS 过滤过于相似的相邻帧（阈值 0.05），主实验采用 4–8 帧序列。
- 五个开源权重 VLM 零样本比较，使用统一 prompt、vLLM 约束解码；另分析模型规模、提示词、视觉相似度与序列长度。

## 数据集与评价指标

Table 1：CLEVRER 4,997、CRAFT 858、DriveLM 696、MTL-AQA 338 条序列，主实验共 6,889 条（加总）；CRAFT-long 另有 1,101 条用于长度分析。输入为图像序列及场景描述，输出 yes/no 或合法帧索引。指标为检测/定位 accuracy；检测随机基线 50%。人体对照招募 24 人，各数据集共享对比子集 72 个样本。作者仓库不直接分发原始数据，需依官方数据许可获取。

## 主要结果

Table 2，Qwen3-VL-8B 的结果（%）：

| 数据集 | 时序检测 | 时序定位 | 单帧异常检测 | 单帧异常定位 |
| --- | ---: | ---: | ---: | ---: |
| CLEVRER | 51.9 | 25.6 | 93.3 | 98.9 |
| CRAFT | 53.3 | 24.5 | 98.1 | 96.3 |
| DriveLM | 51.9 | 24.7 | 99.6 | 92.7 |
| MTL-AQA | 57.4 | 43.2 | 94.1 | 99.4 |

人类在各数据集共享子集时序检测为 75.0–91.7%，定位为 83.3–88.9%；同子集没有模型超过 70% 检测或 50% 定位。比较模型包括 Qwen2.5-VL-7B、Gemma-4-E4B、InternVL3-8B、InternVL3.5-8B。以上是原文主实验，不等于微调或所有 prompt 设置的性能上限。

来源：[arXiv 原文 Sections 3–6、Appendix C](https://arxiv.org/abs/2608.23474)，[作者官方 README](https://github.com/marek-hradil/timecatch/blob/main/README.md)。

## 优点

- 帧次序干预保留原始图像内容，减少静态视觉捷径。
- 真实驾驶、竞技跳水与合成物理场景同时评价，并有人类参考。
- 官方仓库提供任务和数据准备脚本说明。

## 局限

- 预印本，正式录用未核验。相邻帧交换只覆盖时序推理的一部分，不等价于长程因果、连续运动或真实异常检测。
- 人类样本有限；主实验经过稀疏采样和过滤，不能外推至 30/60 FPS 的细微病理步态。
- 推断：场景描述、周期对称性和简单低层运动突变均可能影响任务，需分别控制。

## 个人评价

推断：其价值是诊断性评估而非新的动作分类 backbone。应该将原序列/局部 swap/反序/单帧/随机噪声作为受控组，并与简单速度突变及光流基线比较。不要把模型对人工扰动敏感直接解释为理解真实疾病或技术动作。

## 与我的研究关联

推断：可在 ASD gait、PhaseMix、ClinicalGated、滑雪动作质量评价及驾驶员头部扫描中应用同样的 paired temporal intervention。保持患者级划分和内容相同，改变 heel strike/toe off 周围帧顺序；按相位、运动幅度、交换间隔分组评价 temporal detection/localization 与疾病分类变化。周期动作中全周期平移可能语义等价，不能把所有打乱都视为异常。可用骨架、RGB、光流及 VLM 对比检测能力。

## 后续阅读

- 精读 Sections 3–6 与 Table 2、Appendix C/D；复现 swap 与 corruption 两种对照。
- 对比 MedEvidU 的证据对齐，以及现有 gait phase 与运动表征模型的时序依赖。
