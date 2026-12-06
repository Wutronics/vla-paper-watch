# SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning

## 基本信息

- 作者：Haoxiang Ma、Jiahao Jiang、Liqun He、Xiaoxu Xu、Yuxiang Zhou、Ziyan He、Jiafei Cao、Jiaqi Peng、Hangxu Liu、Guosheng Li、Zhaxizhuoma、Hongtao Zhang、Yili Tang、Yunsong Zhou、Yang Tian、Junhao Cai、Yangkun Zhu、Yuan Gao、Xing Gao、Dongzhan Zhou、Ming Zhou、Chunhua Shen、Yao Mu、Weinan Zhang；上海人工智能实验室等（详见原文）。
- 首次公开：2026-12-03（arXiv v1）；状态：arXiv 预印本，未确认会议录用。
- [论文](https://arxiv.org/abs/2612.06090) · [项目页](https://sage-physicalai.github.io/sagevla-a2/) · [代码](https://github.com/Sage-PhysicalAI/SageVLA-A-series)

## 研究问题

传统 VLA 多以短观测历史预测动作，缺少对已完成步骤、当前状态和近期子目标的统一建模，因此新指令与长程失败恢复较难。

## 核心方法

在共享自回归视觉语言骨干中统一长视觉历史、结构化文本推理、离散未来图像与动作 token，并以轻量流匹配解码器执行连续控制。前向与逆向图像动作建模帮助学习动力学和目标方向；训练数据约 1.8 万小时机器人演示和 300 万多模态问答样本。

## 实验与主要结果

- 在训练出现过的 ARX-ACONE、ARX-LIFT2 机器人上，不针对测试任务微调；测试任务、指令和摆放未见，物体大多未见。去掉推理文本后，目标抓取成功率由 85.7% 降到 47.6%，三明治组装阶段进度由 70.0% 降到 10.0%；倒液体反而从 82.2% 升至 91.1%，说明文本并非总有益。
- 专项微调的真机电缆解缠成功率 80.0%，对比基线 46.7%；另测 MOF 反应准备与灵巧手开瓶。
- X2Real 桌面操作成功率 52.33%，对比 Wall-OSS-preview 的 39.91%；移动任务 76.67% 对 58.33%。还报告 RoboDojo、WET-OP 和时间历史消融。

## 研究价值

将语义推理、未来视觉建模与连续控制置于一个 VLA 训练框架，并用真实机器人新任务检查组合泛化。代码仓库与模型检查点提供研究入口。

## 局限与待验证点

所谓零样本是新任务零微调，测试机器人形态已见于预训练；训练规模很大。文本推理对快速反应任务可能有害，跨未见机器人形态仍须微调。代码仓库部分评测条目仍标注待发布。

## 综合质量评价

- AI 评分：86/100（创新 22/25，实验 21/25，VLA 价值 19/20，真机与泛化 17/20，可复现 7/10）。
- 依据：真实新任务、强基线、消融及多基准验证；大规模训练和部分未发布评测降低复现性。推荐理由：对 VLA 推理和长程任务有直接启发。阅读优先级：推荐。评分为 AI 辅助判断。

资料：[原文 HTML](https://arxiv.org/html/2612.06090)、[项目页](https://sage-physicalai.github.io/sagevla-a2/)。
