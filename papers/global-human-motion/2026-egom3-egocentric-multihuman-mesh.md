---
title: "EgoM3: Multi-View Multi-Human Mesh Reconstruction from Egocentric Videos"
authors: "Yamato Hokari, Zhifan Zhu, Ryosuke Hori, Hiroyuki Deguchi, Hideo Saito"
venue: "arXiv:2611.38950"
year: 2026
reading_date: 2026-12-11
status: skimmed
tags:
  - moving-camera
  - egocentric
  - multiview
  - world-hmr
  - diffusion
---

# EgoM3: Multi-View Multi-Human Mesh Reconstruction from Egocentric Videos

## 基本信息

- **作者：** Yamato Hokari, Zhifan Zhu, Ryosuke Hori, Hiroyuki Deguchi, Hideo Saito
- **会议/期刊：** arXiv:2611.38950
- **年份：** 2026
- **首次提交：** 2026-11-28
- **阅读日期：** 2026-12-11
- **阅读状态：** `skimmed`
- **论文状态：** 预印本，正式录用未核验
- **标签：** `moving-camera`、`egocentric`、`multiview`、`world-hmr`、`diffusion`
- **论文：** https://arxiv.org/abs/2611.38950
- **代码：** 暂无
- **数据集：** [EgoHumans](https://rawalkhirodkar.github.io/egohumans/)
- **项目主页：** 暂无（论文列出的作者项目入口本次未能直接访问）
- **价值类型：** Baseline / Method Module / Related Work
- **阅读优先级：** 极高

## 一句话总结

仅用多人佩戴的同步 RGB 相机，结合人体与场景双编码器、几何身份关联及扩散补全，恢复共享坐标中的多人体运动。

## 研究问题与动机

相机独立移动、人体跨视角身份未知、佩戴者不能看到自己且存在观测空窗。相比需要给定共享坐标相机轨迹的 Everybody Tracking Every Body，本文从 RGB 开始估计相机。

## 核心方法

1. 冻结 Pi3X 与 Multi-HMR，联合处理多相机八帧窗口，采样头部位置的 scene token 并与 human token 拼接，用轻量 MLP 和输出头估计 SMPL-X；相机来自 Pi3X。训练 20 epochs。
2. 在共享坐标中以 Sim(3) 对齐后的 17 个 COCO joints、头部位置与朝向构造匹配代价，执行双向最近邻和阈值过滤，跨时间与跨视角贪心合并，并用头部—佩戴相机几何关联身份。
3. 以相机轨迹作为 EgoAllo 条件，以可见人体的 head-relative joints 的 Huber 误差、关节加速度和接触脚速度作为 DDIM guidance；每个去噪步进行 25 次 Adam 优化。

## 数据集与评价指标

EgoHumans 共 133 序列、7 种场景，每序列 2–4 人，参考由额外 8–15 台外部相机取得；四种活动训练，tagging、Lego assembly、fencing 共 34 序列测试。PA-MPJPE 每人每帧 Sim(3)；WA-MPJPE_100 每人每 100 帧共享 Sim(3)；RA-MPJPE_100 每 100 帧全部人共同 Sim(3)，三者单位 mm。Jitter 为 km/s³，Accel 为 mm/frame²，Foot Sliding 为 mm/frame。

## 主要结果

| 方法 | PA-MPJPE | WA-MPJPE_100 | RA-MPJPE_100 | Jitter |
| --- | ---: | ---: | ---: | ---: |
| Pi3X + EgoAllo | 150.9 | 220.7 | 258.3 | 0.278 |
| ReID + Interpolation | 64.8 | 203.4 | 298.9 | 1.208 |
| EgoM3 | 77.6 | 145.5 | 198.1 | 0.241 |

Table 2：去掉 observation loss 后 WA 212.5、RA 269.1；去掉 temporal loss 后 jitter 0.292；去掉 foot contact loss 后 Foot Sliding 由 23.9 增至 30.6。

## 优点

共享群体对齐指标比逐人对齐更能揭示相对定位错误；消融区分了观测约束与时序/接触约束的作用。

## 局限

作者指出长时间缺失观测会损害细节，且相机估计误差传递到 ReID；仅一个数据集、至多四人，群体指标不直接评估接触交互。**推断：**分段 Sim(3) 不能证明绝对公制尺度；没有独立相机 ATE/RPE 改善证据。头戴相机约束不能直接用于手持双360°；静止脚约束不适用于滑雪滑动。

## 个人评价

**推断：**保留插值作为局部姿态强对照，而非声称扩散在每个指标都更好。把 observation dropout 与相机噪声分开控制。

## 与我的研究关联

**推断：**对于双360°滑雪，以左右手相机各自的装备/手腕几何替代头戴相机约束；用跨视角观测引导 motion completion，分别评价可见与不可见帧。相机与人体仍需独立 GT，并增加 camera-only / human-guided camera refinement 对照。

## 后续阅读

优先 Sections 3.3–3.5、Tables 1–2；复现几何关联和 observation-guided completion。对照 Everybody Tracking Every Body、Jojo4D、LoP3R。
