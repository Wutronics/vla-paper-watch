# Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World

## 基本信息

- 作者：Kuangji Zuo、Jiaqi Bai、Zhuoyuan Yu、Wenqi Liang、Chuhao Zhou、Bofan Lyu、Hengyu Dai、Junpeng Zhang、Tong Li、Yiyan He、Zhiqin Zhang、Fengrui Huang、Wenrui Hu、Daoyuan Zhu、Yuhang Zhang、Yuman Gao、Jindou Jia、Jiahua Dong、Jianfei Yang；南洋理工大学 MARS Lab、特伦托大学、Sharpa、新加坡具身人工智能中心。
- 首次公开：2026-12-07（arXiv v1）；状态：arXiv 预印本，未确认会议录用。
- [论文](https://arxiv.org/abs/2612.11498) · [项目页](https://humanoidworld.github.io/)；项目页标示代码待发布。

## 研究问题

人形机器人需把行走、姿态和灵巧手操作串成真实环境中的长任务。现有模拟基准的场景真实性、可交互物体类型与跨场景、跨本体评测不足，难以判断 VLA 能力能否迁移到实体机器人。

## 核心方法

以 LiDAR 和三维高斯重建 50 个真实场景，搭建 1,000 个覆盖刚体、关节、可变形、颗粒和液体交互的资产，以及 100 项基础、长程和灵巧操作任务。Humanoid Composer 编码代理按阶段规划、生成并验证示教程序，复用已验证技能，收集随机化演示。基准覆盖 Unitree G1 与 H2，使用任务谓词评估阶段和最终成功。

## 实验与主要结果

- 在十项代表任务中，对 ACT、FM-DiT、FLASH、GR00T N1.7、Ψ0 和 Fast-WAM 比较；每任务 100 条物理验证演示。H2 双手开瓶，ACT 成功率 78%，GR00T N1.7、Ψ0、Fast-WAM 分别为 10%、42%、16%，说明预训练 VLA 并未普遍胜过模仿基线。
- 泛化评测每方法每任务 300 次，包括外观、位置、物体几何、初始姿态和新场景。跨房间七阶段取瓶任务中，两种 VLA 都仅成功 2/50 次；新场景里的篮筐搬运六种策略均失败。
- 真机 Unitree G1 上，仿真训练后的 GR00T N1.7 与 Ψ0 在柜门关闭任务分别达到 78% 和 70% 成功率；九个策略任务对的仿真与真机成功率相关系数为 0.910，但真机平均低 23.1 个百分点。复合的脚踏垃圾桶任务零样本均失败，以 10 条真机演示微调仿真预训练策略后，两者分别达到 40% 和 20%。

## 研究价值

提供更贴近部署空间的人形移动操作评测，并用阶段指标定位 VLA 长任务失败原因；真机配对结果为 Sim-to-Real 与跨场景泛化研究提供可检验的基线。它是评测与数据系统贡献，不是新 VLA 策略。

## 局限与待验证点

100 项任务中，论文重点定量对比集中于十项代表任务；真机评测仅 G1，H2 的灵巧手迁移未验证。项目页显示代码尚未发布，基准复现和跨机构独立验证仍待完成。已报告的零样本真机成功率仍低于仿真。

## 综合质量评价

- AI 评分：83/100（创新 21/25，实验 23/25，VLA 价值 19/20，真机与泛化 16/20，可复现 4/10）。
- 依据：真实场景重建、跨本体任务、六类强基线及配对真机试验；代码未发布和覆盖面限制评分。推荐理由：以可量化的跨场景、跨房间、真机证据揭示人形 VLA 瓶颈。阅读优先级：推荐。评分为 AI 辅助研究判断。

资料：[arXiv 原文 HTML](https://arxiv.org/html/2612.11498)、[作者项目页](https://humanoidworld.github.io/)。
