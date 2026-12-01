---
title: "Fall Risk and Gait Analysis in Community-Dwelling Older Adults using World-Spaced 3D Human Mesh Recovery"
authors: "Chitra Banarjee, Patrick Kwon, Ania Lipat, Rui Xie, Chen Chen, Ladda Thiamwong"
venue: "CVPR 2026 Workshop (CVBW); arXiv:2604.11961"
year: 2026
reading_date: 2026-12-02
status: skimmed
tags:
  - medical-ai
  - clinical-gait
  - world-hmr
  - fall-risk
  - mixed-effects
---

# Fall Risk and Gait Analysis in Community-Dwelling Older Adults using World-Spaced 3D Human Mesh Recovery

## 基本信息

- **作者：** Chitra Banarjee, Patrick Kwon, Ania Lipat（workshop 页为 Ania L. Lipat）, Rui Xie, Chen Chen, Ladda Thiamwong
- **会议/期刊：** CVPR 2026 Computer Vision for Biomechanics Workshop (CVBW)，官方 workshop 收录页已核验；arXiv 首次提交 2026-04-13；正式 proceedings DOI 暂无核验
- **年份：** 2026
- **阅读日期：** 2026-12-02
- **阅读状态：** `skimmed`
- **标签：** medical-ai, clinical-gait, world-hmr, fall-risk, mixed-effects
- **论文：** https://arxiv.org/abs/2604.11961
- **代码：** 暂无
- **数据集：** 暂无
- **项目主页：** 暂无（[官方 workshop 论文页](https://cvbw2026.github.io/_pages/7.html)）
- **推荐类型：** 相邻前沿；近期重要论文补读
- **价值类型：** Baseline / Method Module / Related Work；**阅读优先级：** 高

## 一句话总结

用 GVHMR 的世界坐标骨架量化社区老年人 TUG 步态，并结合可穿戴传感器和混合效应模型验证部分指标及其与自评跌倒风险的关联。

## 研究问题与动机

传统社区步态检查常只测速度，仪器化动捕难以普及；研究考察普通单目视频能否恢复具有解释意义的时空步态指标，及其与风险量表的关联。

## 核心方法

1. GoPro Hero 12 拍摄 Timed Up and Go (TUG)，每次评估三次试验，视频 30 fps。
2. GVHMR 恢复重力对齐的 SMPL-X 世界轨迹，计算 24 个三维关节。
3. 平滑踝部、髋部和肩部轨迹，以峰值检测提取 step time、step length/width、起坐及转身时长。
4. 以 XSENSOR 系统的 60 Hz 踝部惯性信号作为 step time 的独立参照；使用 Spearman correlation 和含年龄、风险量表及受试者随机效应的 LME。

## 数据集与评价指标

- 52 名社区老年人、207 段 TUG 视频，平均年龄 74.2 ± 7.81 岁；其中 30 次评估共 90 个试验有同步惯性参照。
- 18 人在相隔至少两个月的两次评估中重复参与，论文将不同时间点评估视为独立；附录模型 N 达 70，不应误报为 70 位独立个体。
- 风险参照：STEADI、Short FES-I、BTrackS；相关系数、显著性、ICC、边际和条件 R²。未见不同 HMR backbone 的同协议定量对比。

## 主要结果

- Sec. 4.2：视频与惯性信号 step time 的 Spearman ρ=0.673（90 次试验，p<0.001），视频结果存在系统性低估。
- 附录 Table 6：STEADI 对 step length 的回归系数为 −1.36（95% CI −2.03 至 −0.68，p<0.001）；Short FES-I 为 −1.04（p=0.001）。
- STEADI 模型 ICC=0.81、边际 R²=0.210、条件 R²=0.848；不能把条件 R² 当作未见受试者预测性能。
- 未发现风险量表显著预测转身时长。正文 Discussion 中 STEADI 与起坐时间的方向措辞和结果存在潜在不一致，此处不据此引用方向。

## 优点

- 真实社区数据而非仅健康实验室动作；提供独立惯性参照与受试者重复测量分析。
- 从 world-space HMR 到临床可解释时空参数的流程清晰。

## 局限

- 作者指出 pilot 样本较小；转身策略差异影响事件分割。
- **推断：**仅 step time 有直接惯性对照，空间步长及世界轨迹缺独立公制 GT；相关性不能证明一致性，且系统性低估尚未消除。
- **推断：**同一受试者跨时间点视作独立可能低估相关性；应保留真实 patient ID 的层级。风险量表相关不等于未来跌倒预测或疾病诊断。

## 个人评价

**推断：**适合作为临床测量和统计设计参考，而不是新的 HMR backbone。需补 Bland–Altman、绝对误差、重复性与前瞻性验证。

## 与我的研究关联

**推断：**在 ASD 步态视频中，可从世界或固定地面坐标提取步长、步时、躯干及骨盆轨迹，结合临床影像指标做患者级混合效应分析；将 engineered features、3D pose encoder、RGB 与融合模型分开比较。对于滑雪，可借鉴转弯事件分割及重复 trial 统计，但不能直接套用步行脚部事件定义。

## 后续阅读

- 精读 Sec. 3.3–3.4、4.2–4.3 与 Appendix Table 6、Sec. 11。
- 以 GVHMR 与 SAM 3D Body 的骨架指标对比，使用独立 OptiTrack 检查测量偏差。
- 来源：arXiv 正文与官方 CVBW 论文页；代码、原始临床数据及独立项目暂无核验。
