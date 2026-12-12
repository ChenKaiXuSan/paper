---
title: "Two-Stage Multi-Modal Fusion with Adaptive Alignment for Action Quality Assessment"
authors: "Kanglei Zhou, Ruizhi Cai, Xinning Wang, Yijian Zheng, Liyuan Wang, Jianguo Li, Xiaohui Liang"
venue: "International Journal of Computer Vision, 134, 417 (2026)"
year: 2026
reading_date: 2026-12-13
status: skimmed
tags:
  - action-quality-assessment
  - multimodal
  - clinical-motion
  - sports
  - optical-flow
  - skeleton
---

# Two-Stage Multi-Modal Fusion with Adaptive Alignment for Action Quality Assessment

## 基本信息

- **作者：** Kanglei Zhou, Ruizhi Cai, Xinning Wang, Yijian Zheng, Liyuan Wang, Jianguo Li, Xiaohui Liang
- **会议/期刊：** International Journal of Computer Vision, 134, 417 (2026)
- **年份：** 2026
- **发表/提交日期：** 2026-09-02（正式发表）；2026-07-08（arXiv）
- **阅读日期：** 2026-12-13
- **阅读状态：** `skimmed`
- **标签：** `action-quality-assessment` `multimodal` `clinical-motion` `sports` `optical-flow` `skeleton`
- **论文：** https://link.springer.com/article/10.1007/s11263-026-02960-7；https://arxiv.org/abs/2607.07438
- **代码：** https://github.com/Craaaaazy666/DualAlign
- **数据集：** https://github.com/Craaaaazy666/DualAlign（MM–JDM 申请入口，非公开直接下载）
- **项目主页：** 暂无

## 一句话总结

DualAlign 先对齐 RGB、光流和骨架，再引入文本，针对临床和体育动作质量评分缓解异质模态干扰。

## 研究问题与动机

动作质量评价需区分细微运动差异，而 RGB 单模态难以呈现结构和运动信息；视觉与文本过早联合可能干扰视觉表征。

## 核心方法

Section 3：借鉴多方表示对齐，先学习视觉三模态共享结构，再通过视觉—文本对齐、时序调制与融合输出动作质量等级/分数。使用 VST 提取 RGB 特征、I3D 提取光流特征，输入统一采样 103 帧。临床文字来自模板化 GPT-4o 初稿与儿科医生审校，包括动作、受试者与体检描述；作者称避免不可从视频观察的严重度线索。骨架由 MMPose HRNet-W32 自动提取，光流采用 Farneback。

## 数据集与评价指标

arXiv v1 Section 4.4：MM–JDM 29 名 3–15 岁患儿，1,639 个样本、12 类动作，包含多次随访；RG 1,000 视频（每项 200/50 训练/测试，四项），Fis-V 500 视频（400/100），分别预测 TES、PCS。指标 SRCC、rMSE、Accuracy；MM–JDM 采用动作特定模型。受试者独立划分未充分核验。GitHub README 另列 1,863 样本、14 类，不能直接混用；数据申请需协议及伦理条件。

## 主要结果

原文 Tables 3–5（arXiv v1，与正式出版摘要对应）：

| 数据 | 对照 | SRCC 对照 | DualAlign |
| --- | --- | ---: | ---: |
| MM–JDM | DAE | 0.6428 | 0.8544 |
| MM–JDM | MVLA | 0.6030 | 0.8544 |
| RG | MLAVL | 0.849 | 0.878 |
| Fis-V | MLAVL | 0.823 | 0.872 |

MM–JDM 平均 rMSE 2.363（DAE 3.036），平均 accuracy 87.41%。Action 10 部分单模态方法更优。体育数据分别重新训练，并非临床模型零样本外部验证。21.16 是 SRCC×100 的绝对差，不是相对提升百分比。

## 优点

- 视觉模态先对齐，文本后融合，适合异质信息及有限标签。
- 同时报告排名相关、误差及分类准确率，跨不同动作质量评分领域检验架构。

## 局限

- 作者指出严重病例稀少、等级不均衡；单中心 29 名患儿的多次采样无法等同独立患者数。
- 推断：临床文本可能携带等级/身份线索，需要 text-only 与患者独立验证；代码 README 与论文样本数、动作数不同，应核对版本和 split，不能将体育域重训视作临床外部验证。
- 出版社全文需订阅，本笔记实验数值来自 arXiv v1 正文与截图；代码未运行。

## 个人评价

推断：价值类型 Method Module / Baseline / Dataset / Related Work；阅读优先级高。尤其适合比较先对齐视觉再引入临床知识与直接 FiLM/concat 的差异。

## 与我的研究关联

推断：ClinicalGated 可先用 RGB、光流、SAM 3D Body 骨架形成视觉表示，再用医生审核的区域/相位概念进行 FiLM 或 cross-attention。滑雪可用运动学技术错误作为辅助概念。应按患者或运动员分组，检查文本捷径、模态缺失、严重度不均衡；使用 SRCC/MAE 评价连续功能，Macro-F1/AUROC 评价诊断。

## 后续阅读

- Sections 3、4.2–4.4、5.2–5.4，重点 Tables 3–5。
- 复现前核对 MM–JDM 数据版本及患者级分割；仅用推理时实际可获得的文本，进行 text-only、视觉-only、同时融合与分阶段融合消融。
