---
title: "Multi-THuMBS: Multi-person Tracking of 3D Human Meshes Beyond Video Shots"
authors: "Jeongwan On, Muhammad Salman Ali, Muneeb A. Khan, Sunwoo Park, Inwoong Moon, Hyung Jin Chang, Jaekwang Kim, Seong Jong Ha, Seungryul Baek"
venue: "ECCV 2026; arXiv:2607.01626"
year: 2026
reading_date: 2026-12-02
status: skimmed
tags:
  - global-human-motion
  - camera-refinement
  - multi-shot
  - human-scene-alignment
  - multi-person
---

# Multi-THuMBS: Multi-person Tracking of 3D Human Meshes Beyond Video Shots

## 基本信息

- **作者：** Jeongwan On, Muhammad Salman Ali, Muneeb A. Khan, Sunwoo Park, Inwoong Moon, Hyung Jin Chang, Jaekwang Kim, Seong Jong Ha, Seungryul Baek
- **会议/期刊：** ECCV 2026（作者项目页确认），arXiv 首次提交 2026-07-02；正式出版 DOI 暂无核验
- **年份：** 2026
- **阅读日期：** 2026-12-02
- **阅读状态：** `skimmed`
- **标签：** global-human-motion, camera-refinement, multi-shot, human-scene-alignment, multi-person
- **论文：** https://arxiv.org/abs/2607.01626
- **代码：** 暂无
- **数据集：** [EgoHumans 官方数据](https://github.com/rawalkhirodkar/egohumans/blob/main/assets/DOWNLOAD.md)；另使用 EgoBody、Harmony4D，本文构造的 multi-shot 切分下载入口暂无
- **项目主页：** https://on-jungwoan.github.io/projects/multi-thumbs/
- **推荐类型：** 紧密相关；近期重要论文补读
- **价值类型：** Baseline / Method Module / Related Work；**阅读优先级：** 高

## 一句话总结

利用镜头切换前后帧的共享三维几何，分阶段联合修正人体和相机，再传播至各镜头，保持多人轨迹和身份一致。

## 研究问题与动机

连续视频 HMR 往往假设相机运动连续；剪辑或视角突变会破坏世界坐标定位与身份匹配。单人跨镜头方法不足以处理多人及可见人数变化。

## 核心方法

1. PySceneDetect 切分镜头；4DHumans 提供 SMPL、ViTPose 提供二维关节，Grounded SAM 提供人体 mask。
2. VGGT 从切换边界的两帧恢复共享场景点云及相机参数；按 mask 提取人体点云。
3. 先初始化人体 root translation，再优化 translation/orientation，最后联合优化人体 root 和边界相机 R/t；使用二维重投影、轮廓与人体表面三维对应损失。Sec. 3.2 最后一阶段为 1500 次迭代。
4. 对齐并传播 DROID-SLAM 镜头内相机轨迹，利用三维距离、姿态与外观匹配身份；全局平滑与跨相机重投影减少边界跳变。

## 数据集与评价指标

- 在 EgoHumans、EgoBody、Harmony4D 的多视角序列人工插入镜头切换；另使用 AVA 与两部情景剧的真实剪辑。EgoHumans 原始库超过 125,000 张 ego 图像，不等于本文测试样本量；本文确切测试 clip 数在可读正文及项目页未明确，补充材料待核验。
- 人体：W-MPJPE（首帧对齐）、WA-MPJPE、MPJPE、MPVPE、Accel；相机：ATE；身份：IDs；无三维 GT 视频使用跨镜头 PCK*、Jitter、FS。
- 150 帧 1920×1080 视频在 RTX 3090 上约需 10 分钟。

## 主要结果

- Table 1：EgoHumans W-MPJPE 从 GVHMR 的 404.8 降至 279.0；EgoBody 从 174.0 降至 99.2；Harmony4D 从 244.9 降至 221.0（位置误差沿用原表数值）。
- Table 2：EgoHumans ATE 从 VGGT 的 1.4 降至 0.7，IDs 从 PromptHMR 的 10.40 降至 0.97。ATE 单位在可核验表格未明确，不自行赋单位。
- Table 3：去除相机优化后 W-MPJPE 为 389.7、ATE 为 1.40，完整方法为 278.8、0.77；取消人景对齐后 W-MPJPE 为 882.7。
- Table 4：真实剪辑 PCK* 从 PromptHMR 的 62.7 提高到 90.7；无真实三维 GT，不等于绝对轨迹误差验证。

## 优点

- 相机与人体指标同时报告，并设置去除相机优化的消融。
- 显式分离边界几何估计与镜头内部相机追踪，避免全视频稠密重建的成本。

## 局限

- 作者明确限制于同一物理场景的镜头切换；跨完全不同场景的连续三维轨迹不成立。
- 离线优化耗时；测试 clip 数、完整代码与本文专用切分尚未核验。
- **推断：**边界对齐收益不能直接证明连续双移动 360° 相机的逐帧 metric scale、rotation drift 均得到修正。

## 个人评价

**推断：**最值得复现的是分阶段优化和 w/o cam 消融。相机优化有效不等于已经验证双向反馈的全部路径，应该将仅人体约束、仅背景几何、两者联合独立比较。

## 与我的研究关联

**推断：**双 360° 滑雪可将同步跨相机重叠帧作为共享几何锚点，以球面重投影代替普通透视投影；把边界传播改成持续关键帧更新。分别统计相机 ATE/RPE、未尺度对齐误差、W-MPJPE 与局部关节误差。注意同一 360° 的虚拟 crop 与两台不同中心物理相机不能使用相同约束。

## 后续阅读

- 精读 Sec. 3.2–3.5、Tables 1–3，复现先 root 后 camera R/t 的优化顺序。
- 对照 HumanMM、COHERE4D 与 PACE，区分跨镜头对齐、稠密尺度校准和连续相机修正。
- 来源：arXiv 正文、作者项目页、EgoHumans 官方数据页；未核验项目专用代码或 DOI。
