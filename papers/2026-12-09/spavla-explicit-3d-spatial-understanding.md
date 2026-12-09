# SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation

## 基本信息

- 作者：Bin Wang、Xinyi Chen、Mengchen Ma、Pingrui Zhang、Weipeng Zhong、Xiaoxu Xu、Jingli Lin、Shuai Yang、Jiafei Cao、Jingbo Wang、Kailin Li、Weinan Zhang；浙江大学、上海人工智能实验室、复旦大学、东南大学、上海交通大学、香港科技大学。
- 首次公开：2026-12-07（arXiv v1）；状态：arXiv 预印本，未确认会议录用。
- [论文](https://arxiv.org/abs/2612.11628) · [项目页](https://blinleaf.github.io/spavla/) · [代码仓库](https://github.com/blinleaf/SpaVLA)（核查时仓库为空）

## 研究问题

现有 VLA 从视觉语言模型继承语义知识，却难以可靠地按物体三维位置、距离和参照系选择操作目标。仅注入几何特征或监督二维框与轨迹，不能保证空间推理结果真正影响动作。

## 核心方法

利用 Bridge、Fractal 和 DROID 的 5.4 万条机器人演示构建 ManiSpatial-565K，共 565,305 个与操作轨迹对齐的三维空间问答。SpaVLA 将冻结的 VGGT 几何特征融入视觉语言骨干，分阶段训练空间问答与流匹配动作专家。执行时先生成目标或目的地的明确空间答案，再让动作专家读取这一答案及场景特征；相较于只融合几何特征的 SpatialVLA、Spatial Forcing，增加了可检查的空间决策到动作路径。

## 实验与主要结果

- 自建的 SimplerEnv-Spatial 含 20 个空间指代与推理任务、每模型 1,440 次评测；成功率 65.6%，高于使用相应训练配方适配的最强基线 InternVLA-M1 的 37.3%。标准 SimplerEnv Google Robot Visual Matching 成功率为 83.1%。
- 在 Franka Research 3 上，各方法均使用 1.2 小时真机数据。常规设置成功率 94.4%（18 次），切片重排 83.3%（18 次），餐盘位移超过 20 厘米时 68.8%（16 次，π0.5 与 InstructVLA 均为 0%），光照变化时 56.3%（16 次）。
- 消融显示移除空间问答训练后，空间任务成功率由 65.6% 降至 43.6%；相同最终检查点在推理时只用原始指令为 48.8%，显式答案条件控制达到 65.6%。这支持“空间答案参与动作选择”，但新基准由作者提出，仍需独立复核。

## 研究价值

提供空间监督数据、任务基准和可解释的三维决策路径，适合研究开放词汇指令中的目标消歧与 VLA 真机布局泛化。项目页列有数据、模型和基准资源，具有后续复现价值。

## 局限与待验证点

真机仅一个 Franka 场景，光照变化成功率降至 56.3%；移动操作、双臂与长程任务未验证。空间答案在每条指令中仅生成一次，出现初期误判后可能难以恢复。代码仓库核查时为空，完整复现条件尚需确认。

## 综合质量评价

- AI 评分：88/100（创新 23/25，实验 23/25，VLA 价值 19/20，真机与泛化 17/20，可复现 6/10）。
- 依据：强基线、真机布局扰动、训练与推理消融均有定量证据；真机范围和代码可用性限制评分。推荐理由：把显式三维空间推理与动作控制连接，并验证空间答案的因果作用。阅读优先级：推荐。评分为 AI 辅助研究判断。

资料：[arXiv 原文 HTML](https://arxiv.org/html/2612.11628)、[作者项目页](https://blinleaf.github.io/spavla/)。
