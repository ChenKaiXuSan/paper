---
title: "Dwell3R: Streaming 4D Human-Scene Reconstruction with Persistent Spatiotemporal Memory"
authors: "Pradyumna YM, Yuxuan Xue, Xianghui Xie, István Sárándi, Gerard Pons-Moll"
venue: "arXiv:2612.17158"
year: 2026
reading_date: 2026-12-12
status: skimmed
tags:
  - world-hmr
  - moving-camera
  - scene-memory
  - temporal-memory
  - human-scene-contact
  - streaming
---

# Dwell3R: Streaming 4D Human-Scene Reconstruction with Persistent Spatiotemporal Memory

## 基本信息

- **作者：** Pradyumna YM, Yuxuan Xue, Xianghui Xie, István Sárándi, Gerard Pons-Moll
- **会议/期刊：** arXiv:2612.17158，v1 预印本，未核验会议录用
- **年份：** 2026；提交日期：2026-12-10（UTC）
- **阅读日期：** 2026-12-12
- **阅读状态：** `skimmed`
- **标签：** `world-hmr`, `moving-camera`, `scene-memory`, `temporal-memory`, `human-scene-contact`, `streaming`
- **论文：** https://arxiv.org/html/2612.17158v1
- **代码：** 暂无（项目页 Code 按钮指向的仓库访问失败，未确认实现发布）
- **数据集：** https://rich.is.tue.mpg.de/ （RICH；新 HSI-Hard 的独立下载入口暂无核验）
- **项目主页：** https://pradyumnaym.github.io/dwell3r/
- **价值类型：** Baseline / Method Module / Dataset / Related Work
- **阅读优先级：** 极高

## 一句话总结

通过显式场景表面记忆和门控人体时序记忆，在因果视频流中改善人体与静态场景的接触及世界坐标姿态。

## 研究问题与动机

接触常导致人体遮住其接触的物体表面，而人体姿态也可能被环境遮挡。逐帧修正容易丢失历史表面；仅靠隐式时序状态又难以提供厘米级表面约束。因此作者将场景几何查询与人体长期状态分开维护。

## 核心方法

- 输入为未知标定的单目 RGB 流；输出逐帧相机内外参、累积场景、SMPL-X 人体与接触。LingBot-Map 初始化相机和点图，首帧去人修补后以 MoGe-2 估计单一尺度；NLF/WiLoR 初始化人体，按可见深度比对齐。人体点从场景点图排除。
- NSPNet 维护 2.5 cm voxel hash，每格最多八个历史观测，保存三维点、法向、时间和几何质量信息。Keep head 判断观测可靠性，结合后续射线穿透证据剔除错误表面；read head 预测局部最近表面位置和法向。
- 每个跟踪人体持有 memory token。当前人体探针与历史 token 双向 cross-attention；门控残差读取历史，并以逐元素门控更新记忆，避免将遮挡误写入长期状态。冻结 GRAFT 解码头修正人体参数。推理不访问未来帧。
- 训练分开监督 NSPNet 与人体记忆，使用 BEDLAM2、RICH-train、MAMMA 等数据；GRAFT 主干冻结。

## 数据集与评价指标

- HSI-Hard：239 段（20 clean、188 occlusion、31 truncation），基于 CIRCLE/CHAIRS 的动作和场景渲染，再以深度和分割条件生成视频；底层几何/接触标注由构造获得，不能将生成像素等同于真实采集。
- RICH：158 条固定相机真实测试流。对比 Human3R、UniSH、JOSH3R、GRAFT。
- Contact F1 为 4 cm 阈值的顶点接触指标；PA-MPJPE、WA-MPJPE 单位 mm（后者每 100 帧相似对齐），Accel 为 30 fps 下 root-relative 关节加速度误差，单位 mm/frame²。

## 主要结果

| HSI-Hard（Table 2） | Contact F1 ↑ | WA-MPJPE ↓ | Accel ↓ |
| --- | ---: | ---: | ---: |
| Human3R | 0.2201 | 132.3 | 17.0 |
| UniSH | 0.2382 | 188.2 | 19.7 |
| Dwell3R | 0.4172 | 105.7 | 9.5 |

- RICH：Dwell3R contact F1 0.6049、PA-MPJPE 33.76 mm、WA-MPJPE 72.9 mm；UniSH F1 0.3254。单帧 GRAFT 的 RICH F1 为 0.5773。JOSH3R 加速度误差更低，因此并非所有指标最优。
- Table 4：去掉场景记忆后 HSI-Hard F1 0.3267；去掉两种记忆为 0.3202、Accel 14.7；完整模型 0.4172、9.5。H100 耗时约 0.41 s/frame。
- Appendix I：37 秒 RICH 个例中，无门控记忆在约 13 秒后明显漂移；该个例不是全部序列的平均结果。

## 优点

- 把历史几何证据变成可查询的三维表面，而非仅依赖 latent memory，且分别消融两类记忆。
- 控制遮挡、截断和相机运动的 benchmark 有助于定位失败机制。

## 局限

- 作者明确限定静态场景；移动物体与人体携带装备不在范围内。几何 backbone 未与人体记忆联合训练。
- **推断：**无独立相机 ATE/RPE 对照，不能将人体改善解释为双向相机修正；100 帧 Sim(3) 对齐不能证明绝对尺度。HSI-Hard 的合成域及室内接触不能直接推广至双移动 360° 滑雪。
- 专用代码入口尚未核验可访问，未运行复现。

## 个人评价

**推断：**优先复现门控 memory 和表面查询，而不是直接复制整个 HMR pipeline。需要区分历史证据保留与过度平滑，并检查接触预测的精度和运动真实性。

## 与我的研究关联

**推断：**MotionVGGT + SAM 3D Body 可分别维护带置信度的静态场景 voxel memory 和人体时序 token。双 360° 将两台物理相机的有效场景点投到同一坐标；用球面重投影和独立相机 GT 验证反向修正。雪杖、雪板应作为独立动态装备，接触不等于静止。可比较无记忆、人体记忆、场景记忆、双记忆四种设置，报告 ATE/RPE、W-MPJPE、接触和速度误差。

## 后续阅读

- Sections 4.2–4.3、5、Table 4、Appendix I/J：显式表面 memory、门控和遮挡基准。
- 对照仓库 Human3R、UniCon3R、HiC、EgoM3；进一步检查动态装备的可观测性与尺度。
