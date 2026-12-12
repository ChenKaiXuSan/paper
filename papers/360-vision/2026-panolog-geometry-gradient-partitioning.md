---
title: "Geometry and Gradient-based Partitioning for Panoramic Outdoor Reconstruction"
authors: "Weijian Chen, Weibo Yao, Yuhang Zhang, Xiaolin Tang, Guo Wang, Weijun Zhang, Xitong Gao, Yihao Chen, Hongde Qin, Lu Qi"
venue: "arXiv:2607.08769"
year: 2026
reading_date: 2026-12-13
status: skimmed
tags:
  - 360-vision
  - 3dgs
  - scene-reconstruction
  - geometry
---

# Geometry and Gradient-based Partitioning for Panoramic Outdoor Reconstruction

## 基本信息

- **作者：** Weijian Chen, Weibo Yao, Yuhang Zhang, Xiaolin Tang, Guo Wang, Weijun Zhang, Xitong Gao, Yihao Chen, Hongde Qin, Lu Qi
- **会议/期刊：** arXiv:2607.08769
- **年份：** 2026
- **发表/提交日期：** 2026-07-09（arXiv 首次提交；正式发表暂无核验）
- **阅读日期：** 2026-12-13
- **阅读状态：** `skimmed`
- **标签：** `360-vision` `3dgs` `scene-reconstruction` `geometry`
- **论文：** https://arxiv.org/abs/2607.08769
- **代码：** https://github.com/Insta360-Research-Team/GGPS/
- **数据集：** https://huggingface.co/Insta360-Research/GGPS
- **项目主页：** https://insta360-research-team.github.io/GGPS-Website/

## 一句话总结

PanoLOG 将全景场景粗重建与几何、渲染梯度驱动的分块训练结合，降低大规模 ERP 场景建模成本。

## 研究问题与动机

全景图像覆盖广，普通针孔视锥划分会让各空间块共享过多图像，造成冗余。目标是保持户外场景细节并支持独立块训练，而非恢复人体运动。

## 核心方法

第一阶段以全局 3D Gaussian Splatting 初始化，借助天空球与单目全景深度先验。第二阶段 G²PS 利用视差相关不确定性确定空间范围，按收缩坐标空间划分 Gaussian。相机在块内，或该块位置梯度重要性相对最大块超过 0.8 时纳入训练；各块独立优化，冻结天空 Gaussian，以半开区间和 opacity pruning 合并，避免重复点。见 Sections 3.1–3.2，尤其 Eq. 10–13。

## 数据集与评价指标

Pano360：5,637 张 3840×1920 全景，四处城市场景；NSC/NSK 为 A1 无人机，BAX/NSN 为 X5 手持。提供标定位姿和稀疏点云，7:1 train/test。另测试 Ricoh360、360Roam。指标 PSNR（dB）、SSIM、LPIPS-VGG、模型大小（MB）。对照 H3DGS、CityGaussian、DOGS、Momentum-GS 将 ERP 转为六面透视输入；另有 OmniGS、ODGS、SpaGS 等全景基线。单 RTX 4090、30,000 iterations；默认两块，部分 H3DGS 为八块。

## 主要结果

原文 Tables 1–2：

| 场景/方法 | PSNR | SSIM | LPIPS | MB |
| --- | ---: | ---: | ---: | ---: |
| BAX H3DGS | 20.7104 | 0.6626 | 0.3936 | 7577.6 |
| BAX PanoLOG | 21.3468 | 0.6656 | 0.4169 | 1331.2 |
| NSN H3DGS | 23.4464 | 0.7530 | 0.3018 | 5734.4 |
| NSN PanoLOG | 24.6095 | 0.7508 | 0.3347 | 766.8 |

NSC PSNR 28.1838，H3DGS 27.7787；NSK PSNR 未超过 CityGaussian。渲染质量与模型大小存在取舍，并非所有指标均最佳。原文 Table 3 报告在两个公开全景数据集上优于所列全景与 cubemap baselines。

## 优点

- 真实 X5 户外数据与直接 ERP 输入对消费级全景研究有参考价值。
- 梯度评分提供显式的观测贡献选择机制，不只依赖位置或视锥。

## 局限

- Appendix H.2 明确假设静态场景，运动人车会产生 ghosting；粗阶段仍需显存。
- 推断：使用已标定位姿且以渲染指标为主，不能证明相机轨迹、公制尺度或人体关节精度；未验证双移动相机与低纹理雪面。

## 个人评价

推断：价值类型 Dataset / Method Module / Related Work；优先级高（360 场景模块），不是直接 world HMR baseline。需要检验分块贡献分数在低纹理场景是否可靠。

## 与我的研究关联

推断：对双 360 滑雪的背景地图可先 mask 人体及装备，再使用全景深度与空间分块建立场景 memory；将梯度贡献选择与 LoP3R 的物理相机节点结合时应保留独立相机 ATE/RPE、尺度误差与人体 W-MPJPE，不将 PSNR 当作几何真值。Pano360 可作静态环境预训练/压力测试。

## 后续阅读

- Sections 3.1–3.2、Tables 1–3、Appendix H.2。
- 对照原生 ERP 与 cubemap，测试静态场景、动态 mask、雪地低纹理；代码与数据入口已核验，未实际运行或下载。
