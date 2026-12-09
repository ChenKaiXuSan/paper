---
title: "Nordic Skiing Dataset (NSD): A Pose Estimation Dataset for Performance Feedback in Cross Country Skiing"
authors: "Emil Lundin, Britta Ayano Wilde, Karl Löwenmark, Jérémy Angulo, Ashish Kumar Singh, Petter Kyösti, Andreas Almqvist, Joakim Abrahamsson, Hans-Christer Holmberg, Hamam Mokayed"
venue: "WACV 2026 Workshops (CV4WS)"
year: 2026
reading_date: 2026-12-10
status: skimmed
tags:
  - skiing
  - sports
  - 2d-pose
  - dataset
  - periodic-motion
  - gear-classification
---

# Nordic Skiing Dataset (NSD): A Pose Estimation Dataset for Performance Feedback in Cross Country Skiing

## 基本信息

- **作者：** Emil Lundin, Britta Ayano Wilde, Karl Löwenmark, Jérémy Angulo, Ashish Kumar Singh, Petter Kyösti, Andreas Almqvist, Joakim Abrahamsson, Hans-Christer Holmberg, Hamam Mokayed
- **会议/期刊：** WACV 2026 Workshops (CV4WS)，pp. 473–481
- **发表时间：** 2026 年 3 月（会议；具体在线出版日暂无核验）
- **年份：** 2026
- **阅读日期：** 2026-12-10
- **阅读状态：** `skimmed`
- **标签：** skiing, sports, 2d-pose, dataset, periodic-motion, gear-classification
- **论文：** [CVF 官方全文](https://openaccess.thecvf.com/content/WACV2026W/CV4WS/papers/Lundin_Nordic_Skiing_Dataset_NSD_A_Pose_Estimation_Dataset_for_Performance_WACVW_2026_paper.pdf#page=1)；[Workshop program](https://sites.google.com/unitn.it/cv4ws2026/program)
- **DOI：** 10.1109/WACVW68408.2026.00054（作者机构书目记录确认，DOI 入口未能打开）
- **代码：** https://github.com/brittawi/SkiersProject
- **数据集：** https://www.nordicskiingdataset.se/（有下载链接，但页面仍标注 Disabled until closer to publication；实际下载未核验）
- **项目主页：** https://www.nordicskiingdataset.se/
- **价值类型：** Dataset / Baseline / Related Work
- **阅读优先级：** 高；2026 年重要论文补读，正式 workshop 论文

## 一句话总结

通过无人机跟拍雪地越野滑雪，构建包含不同熟练度、二维骨架、滑行技术周期标签及模拟错误动作的研究资源。

## 研究问题与动机

越野滑雪运动分析多依赖 IMU 或室内滚轮实验；真实雪地视频资源有限。作者与滑雪专家合作采集 skating 技术数据，面向运动周期识别、动作评估和后续教学反馈。

## 核心方法

- DJI Mini 2 手动跟拍正面及侧面，采集 1920×1080、30 FPS RGB。AlphaPose Halpe26 生成初始关键点，迭代人工校订并微调，提供 COCO JSON。
- 将关键点转为相对髋部坐标，按视频 Z-score 归一化；根据周期信号分段，必要时调整窗口，再人工标为 gear 2/3/4 或 unknown（含过渡动作）。
- 比较七种浅层机器学习与 MLP；输入为周期二维骨架特征，输出四类技术标签。MLP 通过 RayTune 调参。

## 数据集与评价指标

- 12 名滑雪者（11 男 1 女），149 段视频，58 正面、46 右侧、45 左侧；不同技能水平，平地越野滑雪。
- 10 人的 18 段视频和 10 短序列有人工校订关键点，共 13,977 帧，其中 9,081 来自 skier 8。论文称 140 段视频共 1,872 周期（各类 652/698/140/382 合计 1,872）。
- 原文同段另写 1,782，且 Section III 与 IV 对排除视频数表述不一致（11 vs 9）；保留原文差异，不自行修订真实样本量。
- 关键点评价使用 normalized distance accuracy（阈值 0.2）与 MSE；gear 分类报告随机周期 90/10 split 的 accuracy 及按人结果。官网另提供 skier-based split，不能与随机 split 指标混同。

## 主要结果

- Table IV 随机 90/10 split：Logistic Regression 86.17%，KNN 86.70%，Random Forest 87.77%，RBF SVM 87.23%，MLP 93.10%。
- Table III MLP 各滑雪者报告均值 90%，skier 10 仅 50%；正文没有充分证明该表为严格 subject-disjoint，因此不标作 LOSO。
- 提供五类专家示范的常见技术错误，如踝部僵硬、推腿方向、推杖提前结束、过度躯干旋转及左右摆动；错误分类与自动教练反馈属于后续工作。

## 优点

- 真实雪地背景、不同熟练度和多种方向，为二维关键点领域适配提供数据。
- 周期切分及错误动作标签比只有整段动作类别的数据更适合研究运动过程。
- 论文与作者数据/代码入口可核验，官网提供按受试者分离的划分。

## 局限

- 受试者少且性别和每人标注数量严重不均衡；部分追踪失败视频被剔除。
- **推断：**随机周期划分可能使同一人、同一视频出现在训练和测试中；93.10% 不能视为未知运动员泛化。
- **推断：**不同方向的无人机视频不等于同步标定多视角；没有独立公制 3D 关节或相机轨迹 GT，不能直接验证 world HMR。平地 XC 与高山滑雪存在动作和装备域差异。
- CVF PDF 直接打开与截图失败，已通过 CVF 官方带页码文本完整核对关键表格及会议 program；数据未实际下载。

## 个人评价

**推断：**作为滑雪二维视觉前端与周期分类的数据参考价值很高，但不应把 2D 标签升级为 3D 真值。原文计数差异需实际读取公开 JSON 后再澄清。

## 与我的研究关联

**推断：**可先评估 SAM 3D Body / 2D pose detector 在雪地、厚衣和雪杖遮挡条件下的 2D 重投影，并按视角与技能分层。将 NSD 周期标注方法迁移到 SkiPoseBench 的转弯分段，利用独立受试者和视频划分验证周期识别；结合真实多机位标定参考或 OptiTrack 才能评价 3D 指标。与 SkiTechCoach 的三维/压力数据互补，不将越野 gear 当作高山转弯标签。

## 后续阅读

- Sections III-B/C、IV–V、Tables III–IV；核对作者代码中周期切分、特征聚合、实际 train/test split。
- 比较通用 2D detector 与雪地微调模型；设置 random-cycle vs skier-disjoint 对照。
- 尚未实际运行代码、下载数据或复现结果。
