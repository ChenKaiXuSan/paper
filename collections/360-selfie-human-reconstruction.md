# 360° Selfie Human Reconstruction

## 研究问题

研究 360° 自拍或伴随式相机中，如何从 equirectangular / fisheye 观测生成多透视视图，并将人体局部 3D、相机运动与世界坐标轨迹统一起来。

## 方法脉络

1. 360° / fisheye 投影与 virtual camera 建模。
2. ERP → perspective views 的人体检测与 3D pose / mesh estimation。
3. 同中心多透视融合与双 360 真实 baseline 几何。
4. 物理相机 trajectory、intrinsics、metric scale 与 near-metric depth 估计。
5. Visual-only OVO、visual-inertial panoramic SLAM 与 long-sequence loop closure。
6. Camera-only geometry 与 human-aware constraints 联合的 world-coordinate human reconstruction。

## 关键论文

- [LoP3R](../papers/360-vision/2026-lop3r-panoramic-pose-graph.md) — 2026-12-02 预印本：将每帧全景建模为单一 SE(3) 节点，同中心虚拟视角由固定旋转派生，保留各视角相对运动边并执行全局优化；相同 DA3 backbone 下 PanoCity ATE 17.658→5.460 m（RIGOR→LoP3R，Sim(3) 对齐）。**推断：**补充 chunk-level → per-panorama hard-constraint graph 路线；双物理相机各自设节点，另加跨相机/人体因子，不应共享中心。原方法 mask 动态人体且未恢复绝对尺度。

- [CoSphere-SLAM](../papers/360-vision/2026-cosphere-slam-multi-agent-panoramic.md) — 2026-11-17 预印本：六面同中心局部跟踪 + SO(3) 球面回环 + 全局 Sim(3) cycle consensus + 逐关键帧尺度图与球面 Gaussian/SE(3) refinement；Holo360D 测试 ATE 0.150→0.082 m（Single→Multi），无逐关键帧尺度为 0.144 m。另在 360Loc 18 条独立日夜轨迹验证跨 session 合并。
- [SAM 3D Body](../papers/3d-human-pose/2026-sam-3d-body.md) — 可作为每个 perspective view 的单目人体恢复前端。
- [FISHnCHIPS: fisheye projection comparison](../papers/360-vision/2025-fisheye-projection-fishnchips.md) — ICRA 2025 使用 7 人、56 序列、202,240 张 fisheye 图像检验 MeTRAbs 的 pinhole、double-sphere、equidistant/cylindrical 和自适应投影，定量说明大 FoV 人体的局部/绝对误差并不总随投影选择同向变化。
- [VGGT](../papers/multiview-geometry/2025-vggt.md) — camera/depth/geometry prior。
- [AnyCam](../papers/multiview-geometry/2025-anycam.md) — casual video camera pose/intrinsics。
- [ViPE](../papers/multiview-geometry/2025-vipe.md) — 直接支持 pinhole / wide-angle / 360 panorama 的 camera intrinsics、trajectory 与 near-metric depth；Web360 提供约 2,000 个 ERP 视频的 camera pose / distance-map annotation。
- [360DVO](../papers/360-vision/2026-360dvo.md) — 针对 monocular ERP/360 视频的深度 visual odometry，用 spherical distortion-aware features 与 omnidirectional differentiable bundle adjustment 直接恢复 360 camera trajectory，并提供真实 360DVO benchmark。
- [PanoAir](../papers/360-vision/2026-panoair.md) — 将 ERP panorama、IMU、distortion-aware hybrid features 与 panoramic loop closure 统一进 metric VI-SLAM，并公开 17 条、15.8 km / 45 min、RTK GT 的真实 UAV panoramic visual-inertial benchmark。
- [Holo360D](../papers/360-vision/2026-holo360d.md) — 109,495 张真实 panorama、75 个 indoor/outdoor scenes，提供 LiDAR-derived mesh/point cloud/depth 与连续 camera pose，可作为 panorama geometry / depth / trajectory pretraining 与 benchmark。
- [PanoVGGT](../papers/360-vision/2026-panovggt-feed-forward-panoramic-reconstruction.md) — CVPR 2026 的原生 ERP feed-forward camera/depth/global-pointmap 联合重建；与 iterative panorama VO/VIO 构成独立 camera-only baseline，PanoCity 提供合成大规模 6DoF/depth supervision。
- [EmbodMocap](../papers/multiview-geometry/2026-embodmocap.md) — 双移动相机的 metric human-scene reconstruction。
- [Kineo](../papers/multiview-geometry/2025-kineo.md) — calibration-free sparse RGB multi-camera geometry。
- [OnlineHMR](../papers/global-human-motion/2026-onlinehmr.md) — moving-camera world-grounded human motion。


- [GeoPano](../papers/360-vision/2026-geopano-spherical-ray-attention.md) — 单张 panorama 的 10 个同中心 perspective crops，使用 spherical-ray cosine candidate mask 限制跨 crop attention，并以局部/全景点云双损失提高一致性；Table 4 显示普通全局注意力不能替代球面约束。

## 当前共识

从同一个 360° 相机切出的 perspective views 共享相同 camera center，主要提供方向和观测完整性的互补，而不是传统 stereo baseline；多台 360 相机则额外提供真实平移几何。ViPE 说明物理 360° 相机的 trajectory 与 depth 可以直接在 panorama / ERP pipeline 中估计，因此 camera estimation 没有必要完全依赖 perspective crop 之后的独立求解。360DVO 进一步说明，直接在 spherical / ERP geometry 中学习 distortion-aware features 并执行 omnidirectional bundle adjustment，在强旋转和大 FoV 条件下可以成为更有针对性的 visual-only 360 camera baseline；但全景视野同时也会包含更多动态前景，因此在人群或强动态场景中可能增加错误匹配。

PanoAir 又补上了另一类关键 camera baseline：在 panorama 上融合 IMU 获得 metric scale，并通过 panoramic loop closure 显式纠正长序列 accumulated drift。其公开数据还同时提供 ERP、dual-fisheye、virtual pinhole、IMU 与 RTK ground truth，因此现在可以更系统地把 `visual-only OVO`、`visual-inertial panoramic SLAM` 和 `human-assisted camera refinement` 分开评价，而不是把所有 camera error 混在最终人体 MPJPE 中。

PanoVGGT 代表原生 ERP 的 feed-forward 多视角几何路线：通过 spherical position embedding、全 SO(3) 增强与 stochastic anchoring，一次预测 camera pose、depth、pointmaps。这与 ViPE 的 panorama geometry pipeline、360DVO 的 visual-only VO、PanoAir 的 VI-SLAM/loop closure 及 Holo360D 的真实 LiDAR geometry supervision 构成互补；其 PanoCity 数据为 UE5 合成，camera pose 主要报告旋转/平移方向角而不是长序列 metric ATE/RPE，不能据此推断 snow-sport camera drift。

Holo360D 进一步补齐了 panorama scene-geometry 数据层：它不是 human-centric benchmark，但提供大规模真实 ERP、LiDAR-derived dense depth/mesh/point cloud 与连续 camera poses。这样可以先独立训练和验证 panorama-level depth / feed-forward geometry，再把 PanoAir 的 metric VIO、360DVO 的 visual-only OVO 与人体约束接到同一研究链中，减少 scene/camera front-end 过弱对最终 world-HMR 结论的干扰。

对于 human-centric reconstruction，更合理的分工是由 panorama-level geometry / VIO 估计物理 camera，再利用多个 perspective views 提供人体细节与跨视角人体约束；如果有 IMU，还应测试人体结构是否在已有 metric-scale inertial prior 的基础上继续降低 camera drift。

GeoPano 给出了同中心虚拟视角的显式 token-level 几何先验。**推断：**同一相机的 crops 可按球面射线关联；不同物理相机的 ray origin 不同，必须改用时变相对几何、深度或 epipolar/reprojection 对应，不能直接用余弦等方向作为同一三维点的条件。其单帧尺度对齐点云结果不能证明世界人体或相机轨迹精度。

## 研究空白

- **推断：**CoSphere-SLAM 补足了 `independent panoramic VO → rigid cross-agent alignment → per-keyframe Sim(3) graph → joint spherical map/pose refinement` 这一 camera-only 路线。它 mask 操作者且依赖静态场景/共视，Holo360D 由单轨迹切段；双 360 滑雪应在独立移动相机 GT 上加入人体因子并比较 joint ATE/RPE、未尺度对齐误差、W-MPJPE，不能将对齐后 ATE 当作绝对尺度验证。
- 公开领域仍缺少与“360° 自拍 + 全身 3D GT + camera trajectory GT”完全匹配的 benchmark；Web360 提供 camera pose / distance map，360DVO 提供 camera trajectory pseudo-GT，PanoAir 提供 RTK camera GT，Holo360D 提供 dense LiDAR geometry 与连续 camera pose，但这些都不是 human-centric full-body 3D benchmark。
- **推断：**ViPE、360DVO、PanoAir 与 Holo360D 可以分别构成 learned panorama geometry、visual-only spherical VO、visual-inertial metric SLAM 与 dense geometry supervision 四类 camera-only / scene-only baselines；将人体从“mask-out dynamic object”升级为显式 camera constraint，并比较 `visual-only / VIO / human-assisted VIO` 的 ATE/RPE，仍有清晰方法空间。
- ERP 重采样、FoV、yaw spacing、人体有效像素与下游 3D pose 误差之间缺少系统评价。
- **FISHnCHIPS 已在 fisheye HPE 上证明 projection choice 与人体张角有关**（大 FoV 时 pinhole 绝对 3D 误差更差），但仍以已知 intrinsics、GT bbox、室内 pseudo-GT 为前提；尚缺 ERP 虚拟相机、跨 seam、双移动 360、camera trajectory 与端到端 world HMR 联合的系统验证。
- Panorama camera ATE/RPE 的改善是否会同步转化为 world-human W-MPJPE/RTE 改善，需要在统一 benchmark 中验证。
- 360DVO 与 PanoAir 都指出 dynamic objects / large occlusion 仍可能破坏 camera estimation；雪地、天空和高速运动正是这一问题的高风险场景。
- PanoAir 的 stitched panorama 使用前后 fisheye optical centers 中点定义 virtual camera center；这种近似对精细 dual-fisheye geometry 和人体三角测量是否足够准确，需要单独验证。
- Holo360D 虽然覆盖 indoor/outdoor 连续轨迹，但不含人体 3D/SMPL/contact GT，因此仍不能直接回答 panorama geometry 提升会不会转化为 human world-motion 提升。
- 现有 panorama VIO/SLAM 基本没有利用人体 velocity、contact、scale 或跨视角 skeleton consistency 作为 camera correction factor。

## 与我的研究关系

用于组织 360 自拍滑雪、多透视 3D kpt fusion、camera-aware joint optimization 和 synthetic/public benchmark 设计。ViPE、360DVO、PanoAir 与 Holo360D 现在可以构成 camera/scene baselines：`learned panorama geometry / visual-only OVO / visual-inertial metric SLAM / dense LiDAR-supervised geometry`，再接 `perspective HMR → human-assisted camera correction → joint world HMR`。这样既可以测试没有 IMU 时人体能否补 camera scale，也可以测试已有 IMU 时人体是否还能修正 rotation/translation drift。

PanoAir 数据的 17 条真实 UAV sequence、最高约 10 m/s 平均速度、快速 yaw、night 和最长约 1.9 km 轨迹，也很适合作为滑雪 camera module 的独立 stress test，先把 camera subsystem 的鲁棒性验证清楚，再进入人体重建实验。Holo360D 则更适合训练/验证 panorama depth 与 feed-forward scene geometry，再测试这种 geometry prior 是否能迁移到低纹理雪地与动态人体场景。

## 下一步阅读 / 实验

- 在同一移动 360 视频上比较 ViPE、360DVO 与 PanoAir-style VI-SLAM 的 ATE/RPE、scale drift、tracking success、速度和 long-loop consistency。
- 在 Holo360D 上复现或使用 fine-tuned Pi3，比较 panorama-specific fine-tuning 对 depth / camera geometry 的改善，再迁移到自己的 360 自拍数据。
- 用 PanoAir 的 ERP / dual-fisheye / virtual-pinhole 三种输入做 projection ablation，检查 stitched panorama virtual-center approximation 对 trajectory 的影响。
- 对 2/4/6/8 perspective views、不同 FoV 和 crop resolution 做人体消融。
- 先用 FISHnCHIPS 复核 `PH crop / DS crop / bbox-angle adaptive crop` 的相对/绝对 3D pose 权衡，再在真实双 360 滑雪数据上按 FoV、距相机距离和跨 ERP seam 分桶，并评价人体误差能否改善 camera ATE/RPE。
- 区分单 360 同中心融合与双 360 有 baseline 融合。
- 比较 panorama-level camera estimation 与 perspective-crop camera estimation，特别关注快速 yaw/pitch/roll 与低纹理雪地。
- 测试 `dynamic mask → human-aware mask → human-as-constraint → human+IMU joint correction`，观察 camera ATE/RPE 与人体 W-MPJPE/RTE 是否同步改善。
