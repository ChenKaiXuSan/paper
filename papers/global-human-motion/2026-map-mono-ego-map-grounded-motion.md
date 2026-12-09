---
title: "Map-Mono-Ego: Map-Grounded Global Human Pose Estimation from Monocular Egocentric Video"
authors: "Hiroyuki Deguchi, Ryosuke Hori, Kotaro Amaya, Tsubasa Maruyama, Mitsunori Tada, Hideo Saito"
venue: "arXiv:2605.20889"
year: 2026
reading_date: 2026-12-10
status: skimmed
tags:
  - egocentric
  - global-human-motion
  - camera-trajectory
  - metric-scale
  - diffusion
  - map-localization
---

# Map-Mono-Ego: Map-Grounded Global Human Pose Estimation from Monocular Egocentric Video

## 基本信息

- **作者：** Hiroyuki Deguchi, Ryosuke Hori, Kotaro Amaya, Tsubasa Maruyama, Mitsunori Tada, Hideo Saito
- **会议/期刊：** arXiv:2605.20889（正式发表状态暂无一手核验）
- **首次提交：** 2026-05-20
- **年份：** 2026
- **阅读日期：** 2026-12-10
- **阅读状态：** `skimmed`
- **标签：** egocentric, global-human-motion, camera-trajectory, metric-scale, diffusion, map-localization
- **论文：** https://arxiv.org/abs/2605.20889；[全文](https://arxiv.org/html/2605.20889v1)
- **代码：** 暂无
- **数据集：** [AIST-Living 作者发布入口](https://deguchihiroyuki.github.io/Map-Mono-Ego-Project/)（页面 Data 链接；未下载）
- **项目主页：** https://deguchihiroyuki.github.io/Map-Mono-Ego-Project/
- **价值类型：** Baseline / Method Module / Dataset / Related Work
- **阅读优先级：** 高；2026 年重要论文补读

## 一句话总结

通过预扫描公制点云提供稀疏绝对相机位姿锚点，以局部 SLAM 连接可靠锚点，再由轨迹条件扩散模型推断世界坐标人体运动。

## 研究问题与动机

单目头戴/颈戴摄像机轨迹可能存在累计漂移、尺度歧义及重力方向误差，而轨迹条件化人体生成会继承这些误差。作者针对可预先扫描的室内环境，检验绝对地图定位是否改善人体运动。

## 核心方法

1. 从激光扫描点云渲染有位姿和三维对应的合成图像数据库；使用 HLoc（NetVLAD、ALIKED、LightGlue）对查询图像进行定位。
2. 依据 PnP 内点数量和比例筛选锚点；附录给出至少 500 内点、50% 内点比例和至少 20 帧间隔。对两锚点之间 DROID-SLAM 轨迹进行 Sim(3) 对齐与 Lie algebra 插值，将终点残差按时间比例分配。
3. 以修正后颈部轨迹和 DINOv2 图像特征条件化 UniEgoMotion 风格 Transformer 扩散网络，输出 SMPL-X root、21 个局部关节旋转及共享 shape；最后逆 canonicalization 返回世界系。原式见 Section 3.2 Eqs. (1–3)。

## 数据集与评价指标

- 训练：EE4D-motion，8 s / 10 FPS。测试：AIST-Living，152 段 8 s / 10 FPS；受试者人数未在已核验正文/附录明确给出。
- 颈戴 RGB 原始 1920×1080，FARO Focus 扫描静态室内地图，Theia3D 经 DhaibaWorks 与 Soma 拟合 SMPL-X 参考运动；已标定内参。
- 对照：EgoEgo 风格 DROID-SLAM + GravityNet + HeadNet，使用同一人体扩散网络，初始位置及朝向用本文结果对齐。
- 指标：neck translation (mm)、neck orientation（旋转矩阵 Frobenius norm，并非角度）、22 关节 MPJPE、序列刚体对齐 MPJPE-Rigid、逐帧 MPJPE-PA、FS、FC、TMR semantic similarity。

## 主要结果

Table 1（baseline → ours）：颈部平移误差 577.3 → 279.7 mm；orientation 0.66 → 0.66；MPJPE 623.0 → 347.5 mm；MPJPE-Rigid 351.0 → 201.3 mm；MPJPE-PA 152.9 → 128.6 mm；FS 16.0 → 11.4 mm；FC 7.8 → 2.2 mm；SS 0.76 → 0.82。Table 2 去除轨迹 refinement 后平移与 MPJPE 超过 10,000 mm，orientation 1.41。来源：上述 arXiv 全文 Sections 4.3–4.5。

## 优点

- 控制人体 decoder 相同，较清楚地隔离相机轨迹条件的贡献。
- 同时评价绝对定位、序列/逐帧对齐姿态与接触代理指标，不仅报告 PA-MPJPE。
- 提供可复核的地图定位锚点筛选和轨迹插值机制。

## 局限

- 需要预扫描高密度点云和已标定相机，受控室内数据不能代表无地图户外雪场。
- 作者承认缺少人体与场景显式接触/防穿透约束。
- **推断：**人体不反向更新相机；颈戴相机与手持雪杖相机的身体关系不同，绝对 MPJPE 仍较大。未核验正式发表、专用代码与数据实际下载。

## 个人评价

**推断：**地图锚点可作为高质量相机参考条件，而非 calibration-free 方案的同等输入 baseline；更值得复现的是锚点间误差传播和局部/全局轨迹质量的独立评价。

## 与我的研究关联

**推断：**实验室可使用预扫描场景或已测量的固定标定物构建公制锚点，分别对左右 360 相机做稀疏重定位和时间插值，再与 SAM 3D Body 融合。雪场无地图时，以可见的固定场景、RTK 或已知装备尺度作为不同条件的消融，不能假设同样可用。报告 camera ATE/RPE、尺度误差、W-MPJPE 和局部关节误差；额外测试 human factor 是否反向改善相机，不将地图辅助误认为人体辅助。

## 后续阅读

- Sections 3.1–3.3、Tables 1–2 及附录 implementation / limitation。
- 对照 EgoEgo、UniEgoMotion、ScaleCurve、LoP3R 与 Jojo4D；验证间隔、内点阈值和地图误配的敏感性。
- 尚未实际运行代码或下载数据。
