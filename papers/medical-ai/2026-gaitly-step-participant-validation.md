---
title: "Individual step and participant mean validation of Gaitly's smartphone video-based gait analysis system"
authors: "Markus Walter von Hacht, Maryam Sheikhi, Bhavya Sehgal, Thomas Truong, Duncan Kirby, Aidan J. Morrison, Sandra R. Hundza"
venue: "Frontiers in Rehabilitation Sciences"
year: 2026
reading_date: 2026-12-05
status: skimmed
tags:
  - clinical-gait
  - markerless-motion-capture
  - gait-phase
  - smartphone-video
  - validation
  - biomechanics
---

# Individual step and participant mean validation of Gaitly's smartphone video-based gait analysis system

## 基本信息

- **作者：** Markus Walter von Hacht（正式版署名 Markus W. von Hacht）, Maryam Sheikhi, Bhavya Sehgal, Thomas Truong, Duncan Kirby, Aidan J. Morrison, Sandra R. Hundza
- **会议/期刊：** Frontiers in Rehabilitation Sciences, 7:1950206（正式发表 2026-11-05，录用 2026-09-20）
- **年份：** 2026
- **阅读日期：** 2026-12-05
- **阅读状态：** `skimmed`
- **标签：** `clinical-gait`, `markerless-motion-capture`, `gait-phase`, `smartphone-video`, `validation`, `biomechanics`
- **论文：** [出版社全文](https://www.frontiersin.org/journals/rehabilitation-sciences/articles/10.3389/fresc.2026.1950206/full)；DOI 10.3389/fresc.2026.1950206
- **代码：** 暂无（文中使用 MMPose，但未核验 Gaitly 专用实现）
- **数据集：** 暂无直接可访问的已核验入口；出版社 Data availability statement 声明 IEEE DataPort DOI 10.21227/n00k-0x66，链接访问受限，未验证下载条件。
- **项目主页：** 暂无
- **价值类型：** Baseline / Method Module / Related Work
- **阅读优先级：** 高（相邻前沿，近期正式论文补读）

## 一句话总结

单目视频的受试者平均步态指标可能非常准确，但单步及摆动相位测量仍有明显误差，必须按评价粒度分别验证。

## 研究问题与动机

便携式视频步态分析希望替代昂贵的专用设备，但已有工作常报告受试者均值，难以判断个体内部步态变异性是否可信。本文同时验证单步/跨步和受试者均值两个粒度，以压力步道作为同步参照。

## 核心方法

侧视 iPhone 13 60 FPS 视频输入 MMPose 全身姿态模型，提取双脚脚跟、第一脚趾及踝关节二维坐标；Savitzky–Golay 平滑后计算足部综合速度，通过 SciPy 峰谷检测识别 stance/swing、heel strike 与 toe off。步长/跨步长使用支撑相足部位置及人体图像高度归一化；结合测量身高恢复空间量。输出 step/stride time、swing/stance time、step/stride length、stride velocity。不是三维 HMR 或疾病分类。

## 数据集与评价指标

10 名 20–65 岁健康成年人，每人七次双向步行试验，最终 912 个 step、781 个 stride；以 120 Hz GAITRite 压力步道作为参照，摄像机固定于步道侧面，距中点 4.83 m。按对应步事件对齐并排除步道之外的步伐。比较 MAE、RMSE、%AE、ICC(2,1)、Bland–Altman bias/LoA、CoV；受试者均值分析 n=10。

## 主要结果

| 变量 | 单步/跨步 ICC | 受试者均值 ICC | 单步/跨步 MAE | 受试者均值 MAE |
| --- | ---: | ---: | ---: | ---: |
| Step time | 0.90 | 0.99 | 0.017 s | 0.004 s |
| Stride time | 0.96 | 0.99 | 0.017 s | 0.005 s |
| Swing time | 0.45 | 0.69 | 0.024 s | 0.016 s |
| Stance time | 0.88 | 0.95 | 0.028 s | 0.018 s |
| Step length | 0.93 | 0.99 | 3.04 cm | 1.40 cm |
| Stride length | 0.97 | 0.99 | 3.34 cm | 2.87 cm |
| Stride velocity | 0.97 | 0.99 | 3.50 cm/s | 2.45 cm/s |

来源：正式版 Tables 1–2。Section 3.3.2 正文把受试者均值 swing ICC 写为 0.63，与 Table 2 的 0.69 不一致；这里明确采用表格值，需复核原始数据。受试者均值步长 %AE=1.85%，跨步长 1.88%。摆动时间单跨步 %AE=5.92%。摆动/支撑误差呈互补趋势，作者认为事件边界定位仍不足。

## 优点

- 同一批同步记录分别在单步和受试者均值层次验证，不只报告相关性或平均误差。
- 同时报告一致性、误差大小和个体内变异性，为临床测量验证提供可借鉴协议。
- 使用普通侧视视频和独立压力传感步道。

## 局限

- 仅 10 名健康成年人，固定侧视、受控步道，不能证明病理步态或户外场景泛化；未验证临床诊断或干预响应。
- 脚部定位、滤波及事件检测误差影响摆动/支撑时间，单步变异性尚需改善；具体事件算法部分涉及专利申请。
- Okaki 资助并提供视频分析，三位作者受雇于该公司；作者声明公司未参与统计验证分析。需独立复验。
- **推断：**同一受试者内多个步伐并非独立样本，后续置信区间宜按受试者聚类或重采样。正文/表格 ICC 不一致需保留。

## 个人评价

**推断：**重要性主要在评价方案而非模型创新。均值上的高 ICC 不保证逐步相位精度，交替的边界误差可能互相抵消，恰恰影响病理步态不对称、变异性分析。

## 与我的研究关联

**推断：**ClinicalGated/PhaseMix 应先验证相位标签，再研究相位条件 FiLM 或 skeleton encoder。对同一侧视 ASD 视频用人工事件标注、压力步道或独立动捕作参考，比较 MMPose/YOLO 的 2D 足部轨迹与 SAM 3D Body 的 3D 轨迹；分别评价 heel-strike/toe-off 帧偏差、步长、摆动/支撑、逐步变异性与患者平均值，按疾病与步速分层，患者独立划分。静态影像学参数不能由这些步态指标直接替代。

## 后续阅读

- Sections 2.2–2.3、3.2–3.3、4，Tables 1–2 与 Bland–Altman plots。
- 对比 [OpenCap](../sports-biomechanics/2023-opencap-human-movement-dynamics.md) 与 [两视角步态事件验证](2026-smartgait-perturbed-walking-two-views.md)。
- **推断：**先实现速度峰谷基线，检查平滑窗口、帧率、脚部可见性以及病理不对称对事件检测的影响；若原始数据可访问，再核对 swing ICC。
