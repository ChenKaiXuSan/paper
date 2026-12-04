# Moving-camera World HMR

## 研究问题

目标是在相机自身运动的情况下，将 camera-relative 人体姿态恢复为稳定、具有尺度意义的 world-coordinate 人体运动，并理解 camera、human 与 scene 三者如何互相约束。

## 方法脉络

1. **Camera estimation / scale**：先获得相机轨迹、内参和 metric scale。
2. **Camera-relative → world**：将 HMR/HPE 输出变换到统一世界坐标。
3. **Tightly-coupled camera-human estimation**：在 SLAM / factor graph 中让人体重投影、人体运动与人体结构直接参与 camera state estimation，而不是只把人体当动态前景。
4. **Human-aware metric camera/scene reconstruction**：利用人体尺寸、位置或运动作为 metric cue，直接校准 monocular depth / SLAM 的尺度与几何，再由 scene/camera 反向约束 world HMR。
5. **Unified recurrent human-scene-camera reconstruction**：在一个 persistent state 中同时恢复多人物 SMPL-X、dense scene 与 camera trajectory，减少多阶段流水线的误差传播。
6. **Multi-moving-camera observation fusion**：利用多个动态相机之间互补、间歇且可靠性不同的 ego/exo 观测，提高世界坐标人体运动的覆盖与姿态精度。
7. **Global refinement / high-order dynamics**：利用时序、人体尺度、接触、motion prior，以及 velocity / acceleration / jerk 等高阶动力学约束修正漂移与不自然运动。
8. **Joint optimization / representation coupling**：让 human、camera、scene 不再单向串联，而是在尺度、特征或优化层互相校正。

## 关键论文

- [Jojo4D](../papers/multiview-geometry/2026-jojo4d-dynamic-bundle-adjustment.md) — 2026-11-27 预印本：ARROW 初始化、RoMa v2 同时刻动态/静态匹配与跨时刻静态 track 联合 BA，显式优化固定 pinhole 内参与逐帧外参。七数据集 373 片段的平均 RPE-R/RPE-t 为 0.36°/0.54°；F1@5 cm 为 91.5%（相似对齐）。不同于纯静态背景 BA，运动点也参与同刻相机约束，但尚无显式人体结构或骨架验证。

- [COHERE4D](../papers/global-human-motion/2026-cohere4d-dense-surface-metric-alignment.md) — 2026-11-24 预印本：同像素可见人体 mesh 与 scene depth 的密集对应 + RANSAC / 跨帧共识进行无训练公制尺度校准，可选逐帧人体平移修正，不依赖地面接触。Bonn Pi3X 的 ATE 8.70→5.65 cm（3DB anchor），EMDB-2 的 G-MPJPE 相对 HAC 2594.9→1203.9（3DB+VGGT-Ω，仅尺度）。不等于完整相机 SE(3) 或关节姿态修正。

- [ScaleCurve](../papers/global-human-motion/2026-scalecurve-temporal-metric-calibration.md) — 2026-11-25 预印本：从人体脚部与局部地面形成尺度观测，以 Student-t / random-walk 联合优化时变 log-scale，按相机平移增量积分。SLOPER4D 受控消融恒定→时变 ATE 7.52→4.36 m，W-MPJPE 708.12→446.83 mm；保留相机旋转/位移方向，后续人体优化固定相机。

- [Fast-camera world-space scale diagnosis](../papers/global-human-motion/2026-fastcam-camera-human-scale-mismatch.md) — 2026 预印本在 616 段高速移动广播视频中揭示：camera VO 与 camera-relative HMR 各自自洽仍可能因组合尺度不匹配导致世界轨迹漂移；由高置信度脚部静止段闭式估计所有人物共享尺度，在 11 对代理参考中将 W-MPJPE 降至 47.02 cm。**区别：**这是 camera-human scale compatibility correction，不是对 camera R/t 的完整显式优化；滑雪接触不代表静止，必须换约束。

- [UniCon3R](../papers/global-human-motion/2026-unicon3r-contact-aware-human-scene.md) — NeurIPS 2026 的 contact-aware recurrent human-scene reconstruction：把局部 metric geometry、scene memory 和时序接触预测变成 HMR latent correction，而不只是旁路的接触标签；在 RICH 上显著改善 world trajectory 与 penetration，但尚未验证 contact→camera ATE/RPE 的显式反馈。
- [AnyCam](../papers/multiview-geometry/2025-anycam.md) — 从 casual videos 恢复 camera pose 与 intrinsics。
- [VGGT](../papers/multiview-geometry/2025-vggt.md) — 通用视觉几何基础模型，可提供 camera / depth / point-map prior。
- [MASt3R-SLAM](../papers/multiview-geometry/2025-mast3r-slam.md) — 将两视图 3D reconstruction prior 嵌入实时 dense SLAM，同时输出 camera trajectory 与 dense geometry，可作为不利用人体的强 camera/scene baseline。
- [Multi-camera dense dynamic reconstruction](../papers/multiview-geometry/2026-dense-dynamic-scene-multicamera-camera-pose.md) — ECCV 2026 自由移动多相机 camera-only baseline：VGGT 宽基线初始化 + temporal/spatial/cross-time 时空连接图 + dense flow/depth/pose 迭代 refinement；在 24 条 2–3 相机 Qualisys GT 序列测试，尚未引入人体反向约束。
- [BodySLAM++](../papers/global-human-motion/2023-bodyslam-plus-plus.md) — 经典的实时 tightly-coupled visual-inertial camera-human factor-graph baseline；人体 joint reprojection 与 motion factors 直接进入 camera optimization，在室内数据上同时将人体 MPJPE 与 camera ATE 相对最强串联 baseline 改善约 26% 与 12%。
- [EgoMo3R](../papers/global-human-motion/2026-egomo3r-joint-egocentric-motion-scene.md) — NeurIPS 2026 作者项目所示的单目 egocentric motion↔camera↔scene **显式交替优化**：由 optical flow / point tracks / monocular depth 估计相机与场景，再用 SMPL-X head trajectory 和 diffusion motion prior 将人体动态反向注入 camera metric/gravity refinement。尤其适合区分仅使用 human prior 的 camera smoothing 与真正的 mutual refinement；其前端依赖 pinhole rectification，尚未验证 ERP / 双移动相机。
- [PACE](../papers/global-human-motion/2024-pace.md) — 3DV 2024 的 monocular joint-optimization baseline；把 human motion prior 与 background point-cloud reprojection 放进 bundle-adjustment-style objective，在 Stage 4 联合优化完整 camera `R_t/T_t` 与人体 motion latent，并在 HCM 上将 DROID-SLAM 初始化的 ATE / ATE-S 从 155.8 / 1670.7 降至 137.5 / 459.7。
- [SynCHMR](../papers/global-human-motion/2024-synchmr.md) — monocular human-aware metric SLAM baseline；用 camera-frame HMR 的人体 metric cue 校准 monocular depth / camera scale，再由 dense scene 条件化 world-space SMPL refinement，在 EgoBody/EMDB 的 camera ATE ablation 中明确证明 human cue 能改善 camera estimation。
- [Human3R](../papers/global-human-motion/2026-human3r.md) — unified all-at-once online recurrent baseline，在同一个 persistent state 中同时预测多人物 SMPL-X、dense scene 与 camera trajectory；约 15 FPS / 8 GB，不依赖预先 detector/SLAM/depth，但 human→camera 的帮助主要是 shared-state / joint-training 层面的隐式互益，而非显式 residual correction。
- [MoRe](../papers/multiview-geometry/2026-more-motion-aware-4d-reconstruction.md) — 显式区分动态物体与 camera motion。
- [Everybody Tracking Every Body](../papers/global-human-motion/2026-everybody-tracking-every-body.md) — 在 2–4 名佩戴者均携带移动 egocentric camera 的场景中，将 VIO 头部/相机世界轨迹与其他佩戴者提供的稀疏 exocentric 人体观测进行可靠性感知 diffusion fusion；证明多 moving-camera evidence 可协同提升 world body motion，但相机轨迹仍作为固定 conditioning 输入。
- [WHAC](../papers/global-human-motion/2024-whac.md) — 利用 camera-frame 人体运动恢复 camera metric scale，再用尺度化相机轨迹反向更新 world human trajectory。
- [SHOW](../papers/global-human-motion/2026-show.md) — 将 human semantic / metric-scale priors 注入 geometry backbone，并用 scene geometry 反向约束 SMPL-X，在 shared metric space 中进行 feed-forward 双向 coupling。
- [Humans as Checkerboards](../papers/global-human-motion/2025-humans-as-checkerboards.md) — 用人体接触提供 metric scale。
- [PhysDynPose](../papers/global-human-motion/2025-physics-based-human-pose-moving-camera.md) — moving-camera world HMR + physics refinement。
- [OnlineHMR](../papers/global-human-motion/2026-onlinehmr.md) — 在线 world-grounded human motion。
- [DuoMo](../papers/global-human-motion/2026-duomo.md) — camera-space / world-space 双 motion prior。
- [HTD-Refine](../papers/global-human-motion/2026-htd-refine.md) — 从视频预测 2D keypoints、3D velocity 与 acceleration，以高阶 temporal dynamics 后优化现有 world-HMR；显著改善 jitter、MPJVE、MPJAE 与多数 global motion 指标，但保持 camera trajectory 为上游固定输入。
- [UniSH](../papers/global-human-motion/2026-unish.md) — feed-forward scene-camera-human metric alignment。
- [JOSH](../papers/global-human-motion/2026-josh-joint-optimization.md) — human-scene-camera joint optimization。
- [TROPHIES](../papers/multiview-geometry/2026-trophies.md) — 多视角 human-scene-camera temporal reconstruction。

## 当前共识

单纯把 SLAM/camera estimator 与 HMR 串联容易把尺度、漂移和动态前景误差传递到 world-space human motion。MASt3R-SLAM 说明 foundation-model 3D prior 已经可以在约 15 FPS 下形成同时输出 camera trajectory 与 dense scene geometry 的强 camera-only baseline；BodySLAM++ 则证明在 stereo visual-inertial factor graph 中，人体现有 joint reprojection、motion model 和 anthropometric priors 可以直接进入 camera optimization，在多人遮挡静态特征时同时降低人体 MPJPE 与 camera ATE。

PACE 对这条历史脉络很关键：它已经在 monocular RGB 中把 human motion prior 与 background SLAM point-cloud residual 放进同一个 global optimization，并在最后阶段直接联合优化每帧完整 camera rotation / translation，而不是只优化 scale。HCM 上 DROID-SLAM 初始化的 ATE 从 155.8 降至 137.5，ATE-S 从 1670.7 降至 459.7，同时 RICH 的 W-MPJPE / WA-MPJPE 相对 SLAHMR 从 571.6 / 323.7 mm 降至 380.0 / 197.2 mm。因此“让人体先验显式反向修正完整 camera trajectory”本身在 3DV 2024 已有明确先例；后续 novelty 更应落在 online / learned、foundation geometry、unknown intrinsics、360/fisheye、multi-moving-camera 与 uncertainty-aware correction 等具体维度。

SynCHMR 又补上了另一种单目路线：camera-frame HMR 的人体尺寸与位置可以作为 metric cue 去校准 monocular depth / SLAM scale，再由恢复出的 dense scene 反向约束 world-frame SMPL。其 camera ablation 中，EgoBody ATE 从 RGB-only 的 80.9 降到完整 human-aware calibration 的 26.4，EMDB 从 400.3 降到 107.0。这说明 human→camera/scene feedback 不只存在于 factor graph / joint optimization，也可以通过 human-aware metric depth / SLAM 实现。因此“首次用人体帮助 camera”不是合理的新颖性表述；更有价值的空间是未知/变化 intrinsics、长序列高速户外、360/fisheye、uncertainty-aware feedback 与现代 learned closed loop。

Human3R 则进一步说明 camera、scene 与 multi-person SMPL-X 可以直接放进同一个 online recurrent persistent state 中统一恢复，避免 detector/HMR/SLAM/depth 多阶段串联，并在 generic camera/depth evaluation 中观察到 human prompt tuning 对几何任务的轻微互益。这使 `camera-only pipeline → BodySLAM++ / PACE-style explicit full-trajectory coupling → SynCHMR-style human-aware metric calibration → Human3R-style unified shared state → modern online / learned spherical joint refinement` 成为更清晰的比较层次。

WHAC 说明 human motion 可以反向提供 camera metric scale，再由尺度化 camera trajectory 更新 world human motion；SHOW 进一步把这种互约束推进到 feature representation 和 joint training 层，让 human semantic/scale prior 改变 scene geometry，同时让 scene point map 与 camera intrinsics 反向约束 SMPL-X；JOSH 则代表更完整的 optimization-based human-scene-camera joint refinement。

Everybody Tracking Every Body 补充了一个此前较少被单独讨论的维度：**多个相机本身都在移动时，observer 的人体观测既是稀疏的，也具有不同可靠性。** 它说明持续的 VIO/head trajectory 可以提供全局位置锚点，而来自其他 moving cameras 的 exocentric pose 可补充局部人体姿态；通过 observer-wise temporal encoding、attentional pooling 与 observation dropout，learned fusion 可以比 hard replacement 或单一 source 更稳定。这意味着多移动相机系统不应只做固定权重 pose averaging，而应显式建模可见性、coverage 和 observation confidence。

HTD-Refine 又补充了另一个重要维度：world-HMR 的质量不能只看位置误差。即使 W-MPJPE 较低，人体仍可能存在 jitter、foot sliding、速度和加速度不自然的问题。显式利用 video-grounded velocity / acceleration 约束可以大幅改善这些动态指标，并在多数情况下同步改善 global position accuracy。因此 camera trajectory、人体位置和人体高阶运动动态应作为三个相关但不同的评价层分别报告。

## 研究空白

- **推断：**Jojo4D 将 `static-only camera BA → synchronous dynamic+static BA → explicit human-structure-aware BA` 区分为更清晰的对照。双 360° 应把同刻人体对应与跨时刻背景对应分开，不把运动关节作为静态点；增加球面投影、骨长/装备尺度及可靠性，独立评价相机 ATE/RPE、绝对尺度与人体 W-MPJPE。原方法的固定 pinhole、同步假设及低共视/高速失效需单独测试。

- **推断：**COHERE4D 提供 `contact-based scale → dense human-surface scale → time-varying scale → full SE(3) refinement` 的互补比较维度。双360 滑雪可验证 spherical pixel correspondence 和服装/装备污染下的尺度鲁棒性，并以独立 GT 分别检验 camera ATE/RPE 与 G-MPJPE；场景深度不一定比人体模型更可靠，需保留 scale-only 消融。

- **推断：**ScaleCurve 使 `constant scale → robust time-varying scale → full SE(3) correction` 成为必须区分的比较层次。双 360 滑雪需要以雪板/坡面接触、已知装备尺度或多中心几何替代普通脚部地面观测，独立评价 scale drift、camera ATE/RPE、人体 W-MPJPE；时变尺度仍不能修复旋转/方向漂移。

- Fast-camera stress test 进一步强调：评测不仅要注入 camera ATE/RPE 噪声，还要**分别控制 camera translation scale 与 human camera-space root scale 的 mismatch**；高动态下二者单独自洽也会组合失败。**推断：**双 360 滑雪应以多视角几何、基线或场景尺度替代广播舞蹈的静止脚条件，同时记录 scale mismatch、world W-MPJPE 和 camera ATE/RPE，以区分尺度补偿与真正相机轨迹 refinement。

- UniCon3R 说明 **接触预测必须进入人体恢复路径** 才能有效改善 physical grounding，补足了仅有人体/scene shared latent 而缺少交互反馈的方向；但该反馈仍主要更新 human latent，而没有证明 contact/human residual 反向修正每帧相机。**推断：**可把 scene support/contact residual 与 spherical keypoint reprojection 一起作为 dual-360 camera refinement 因子，分别评价 W-MPJPE、penetration/foot sliding 和 camera ATE/RPE。
- 新的 EgoMo3R 为 **不可见自身躯干** 的单目头戴视角提供了 motion-prior→camera/scene 的显式反馈，但其 head-camera constraint 与能直接看到滑雪者的 third-person / 双 360° 相机不等价；两者需分别设计观测几何、世界尺度和运动先验，并独立报告 camera ATE/RPE、全局人体 MPJPE 及先验偏置。**推断：**可在双 360° 上尝试以人体重投影一致性替代 head trajectory consistency。
- [Multi-camera dense dynamic reconstruction](../papers/multiview-geometry/2026-dense-dynamic-scene-multicamera-camera-pose.md) 已显示多台**自由移动**相机可用跨时间/跨相机的稠密几何图联合追踪，而不必固定 rig 外参；但仍要求已知内参及时间同步，且人物信息仅被视作动态内容。**推断：**在 dual-360 的球面投影与长序列中，将人体骨长/关键点、cross-view consistency 和观测不确定性加入相机图优化，是区别于纯 camera-only spatiotemporal graph 的更明确实验变量。

- BodySLAM++、PACE 与 SynCHMR 已分别证明 stereo visual-inertial factor graph、monocular full-trajectory joint optimization 与 human-aware metric SLAM 中存在可量化的 human→camera/scene feedback；**推断：**真正仍缺少的是把这类紧耦合扩展到 modern foundation HMR / dense geometry、长距离高速户外、dual-360、未知/变化 intrinsics 与 scale，并形成能够在线稳定工作的 uncertainty-aware learned / differentiable correction，同时评价 camera ATE/RPE 与 W-MPJPE/RTE。
- PACE 使用已知 intrinsics、planar ground 和 batch optimization，并依赖 SLAM 不发生 catastrophic failure；如何在 unknown intrinsics、非平面户外地形、强动态/低纹理和在线条件下保持 full-camera refinement 稳定性仍未解决。
- SynCHMR 仍以 `(W+H)/2` 近似 focal length，并依赖人体尺寸校准 monocular depth；人体尺度/形体建模误差、未知或变化 intrinsics 与 spherical/fisheye projection 如何联合进入 camera-human refinement 尚未解决。
- Human3R 虽然将 human、scene 与 camera 放入同一 persistent state，并显示 human prompt tuning 对 camera/depth 有一定隐式互益，但缺少可单独量化的 `human residual → camera rotation/translation/scale correction` 模块；如何区分 shared representation 收益与真正的 human-to-camera feedback 仍值得研究。
- Everybody Tracking Every Body 已经展示多 moving-camera + reliability-aware human fusion，但其 VIO trajectories 仍是固定 conditioning；如何让 fused body evidence、骨长、contact 或跨 observer consistency **反向修正每个移动相机的 trajectory** 仍未解决。
- 现有多移动相机实验中 observation coverage 往往偏高；长时间完全不可见、observer 数量变化、低纹理导致 VIO drift 时，fusion 是否仍能稳定工作需要更有针对性的 benchmark。
- MASt3R-SLAM 等 camera-only systems 已经把 learned geometry prior 引入实时 trajectory + dense reconstruction，但动态人体通常仍不是用于反向修正 camera 的显式结构约束。
- HTD-Refine 说明 high-order dynamics 能修正 world human motion，但 camera extrinsics 仍作为固定输入；如何让 velocity / acceleration / contact consistency 反向参与 camera correction 仍未充分研究。
- 长距离、高速、低纹理和强旋转场景中的 camera drift 仍是核心问题；SHOW 也明确存在 synthetic-to-real gap，并在 extreme scale / very-small-human 情况下困难。
- 多透视/360 观测如何用于反向修正物理相机 trajectory 尚未形成成熟 benchmark。
- Feed-forward human-scene consistency、unified recurrent state、multi-observer fusion 或 high-order dynamics 改善是否会同步降低 camera ATE/RPE，目前仍需要显式验证。
- BodySLAM++ 使用已标定 stereo visual-inertial setup 与较早的人体前端；其 factor graph 如何推广到 fisheye / ERP projection、modern HMR uncertainty 与 foundation geometry 尚未系统验证。
- MASt3R 的 prior 目前主要基于 pinhole training；高畸变 fisheye / ERP 输入下如何与 360-specific camera estimation 结合仍需单独评估。

## 与我的研究关系

该 collection 可直接支撑 moving-camera 3D human reconstruction 的 Related Work 与 baseline 设计，特别适合组织 `GT camera / camera-only SLAM+geometry / independent camera+HMR / human-assisted scale / BodySLAM++-style factor graph / PACE-style full R/t joint optimization / SynCHMR-style human-aware metric SLAM / Human3R-style unified recurrent state / multi-moving-camera reliability fusion / modern online learned spherical correction / high-order motion refinement` 的递进实验。MASt3R-SLAM 可作为 perspective / rectified-view 下的 camera+scene baseline，与 panorama-level ViPE / 360DVO 并列；PACE 用于证明 monocular optimization 已可让 human prior 反向修正完整 camera trajectory，SynCHMR 用于证明 human metric cue 可改善 camera/scene，Human3R 用于检验 shared-state joint prediction，而后续方法应进一步证明在 360 / unknown-intrinsics / high-speed 条件下还能持续降低 camera ATE/RPE。

**推断：**对于双 360° 跟拍，可以将不同物理相机、不同 perspective crops 或不同时间段的有效人体观测视为 reliability-varying observers，同时把 camera confidence 与 human confidence 共同输入 fusion。可以先复现 PACE-style `human prior + background geometry` full-camera optimization 与 SynCHMR-style human metric depth/scale calibration，再加入 Human3R-style shared state 初始化以及现代人体 reprojection、骨长、contact、velocity、cross-view consistency 等 learned / differentiable residual，验证从 pinhole / known-intrinsics 到 spherical / fisheye dual-360 的增益。

## 下一步阅读 / 实验

- 参考 [UniCon3R](../papers/global-human-motion/2026-unicon3r-contact-aware-human-scene.md) 做 `no contact → contact auxiliary → contact-driven human latent refinement → contact/human-conditioned camera correction` 消融；注意使用独立坡面/鞋底接触 GT，区分 contact F1、scene penetration、相机 ATE/RPE 与人体 world motion 误差。
- 新增 `independent monocular camera VO → multi-moving-camera spatio-temporal graph → +human pose/contact factors` 比较；按相机间 overlap、相机数量、时间同步误差分别报告 camera ATE/RPE、scale drift 和人体 W-MPJPE。优先复现新论文的 graph edge ablation 与两阶段 depth refinement。

- 比较 MASt3R-SLAM、ViPE、360DVO、AnyCam、BodySLAM++、PACE、SynCHMR 与 Human3R 在同一长序列移动相机数据上的 ATE/RPE、scale drift、dense geometry、W-MPJPE/RTE 与 runtime。
- 增加 `independent camera+HMR → human-assisted scale → PACE-style full R/t joint optimization → SynCHMR-style human-aware metric SLAM → Human3R unified recurrent state → modern online / learned spherical correction` 实验，区分 scale calibration、经典几何 joint optimization、shared-state prediction 与 learned feedback 的增益。
- 增加 `single observer → fixed-weight multi-view fusion → confidence-aware observer fusion → human-assisted camera correction` 递进实验，并按 observer 数量与 visibility/coverage 分层报告性能。
- 人为注入 focal、VIO rotation/translation/scale drift，测试 PACE-style full trajectory optimization、SynCHMR-style human metric calibration、BodySLAM++ 风格人体因子与 multi-observer body fusion，区分“吸收 camera error”和“真正反向修正 camera”。
- 同时报告 ATE/RPE、W-MPJPE/RTE 与 MPJVE/MPJAE/Jitter/FS，检查 camera、global pose 与 motion dynamics 是否同步改善。
- 测试人体 2D/3D reprojection、尺度、contact、mask/DensePose prompt、velocity / acceleration 与跨视角一致性对 camera correction 的独立贡献。
- 在长序列滑雪/360 场景中比较 camera-only MASt3R-SLAM、PACE-style full trajectory joint optimization、SynCHMR-style human-aware metric calibration、BodySLAM++-style explicit coupling、Human3R-style unified recurrent reconstruction、reliability-aware multi-observer fusion、feed-forward SHOW-style coupling、recurrent/optimization camera correction，以及 HTD-style high-order dynamics refinement。
- 对 perspective crop、fisheye rectification 与 ERP 做 distortion sensitivity 分析，明确 pinhole-trained 3D prior、known-intrinsics joint optimization、经典 pinhole/stereo human factors、human metric depth calibration 与 360-specific SLAM 的适用边界。
