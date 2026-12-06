# Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models

## 基本信息

- 作者：Bofang Jia、Xinyang Song、Runxu He、Wei Xiao、Fengyin Ke、Haichao Liu、Qi Zhang、Bairan Zhang、Zhenyu Wu、Peizhi Tang、Minghui Lin、Shizhe Zhang、Jingsong Liang、Jingbo Gao、Yuquan Xue、Yudong Lin、Wanhua Li、Ziwei Wang；南洋理工大学、复旦大学、北京邮电大学、新加坡国立大学。
- 首次公开：2026-12-03（arXiv v1）；状态：arXiv 预印本，未确认会议录用。
- [论文](https://arxiv.org/abs/2612.06153) · [项目页](https://bofangjia.github.io/SIP/) · [代码](https://github.com/BofangJia/SIP)

## 研究问题

世界动作模型通常用真实记录画面监督未来预测，但画面相似不代表动作专家能执行所想象的未来。想象与可执行动作之间存在目标错配。

## 核心方法

Self-Imagination Post-Training（SIP）从闭环成功回放保存模型自己生成的未来，将它们作为世界模型的流匹配训练目标，同时冻结动作专家。每条回放只需二值成功标签，使世界模型学习产生已被动作执行验证的未来。

## 实验与主要结果

- 对七种基础 WAM 均有提升。FastWAM-IDM 在未见 LIBERO-Plus 扰动上的成功率从 76.08% 升至 80.15%；RoboTwin 2.0 上 FlowWAM 从 91.79% 升至 93.51%。
- AgileX PiPER 真机标准设置中，Long-WAM 从 63.75% 升至 85.00%；项目页注明每项任务每种条件 20 次。
- 消融：LIBERO-Plus 上用记录画面作目标为 68.49%，用模型自身成功想象作目标为 77.32%；仅更新世界模型优于仅更新动作专家。

## 研究价值

为 WAM 的世界模型提供与动作可执行性一致的后训练信号，避免将未来预测精度等同于控制质量。跨七种 WAM、扰动和真机实验使其适合复现。

## 局限与待验证点

成功回放的想象质量依赖初始策略；罕见失败模式可能无法获得正反馈。真机试验规模及跨机器人迁移仍需扩大。

## 综合质量评价

- AI 评分：86/100（创新 22/25，实验 22/25，VLA 价值 18/20，真机与泛化 16/20，可复现 8/10）。
- 依据：七种基础模型、关键目标消融、未见扰动及真机提升支持结论；真机覆盖有限。推荐理由：明确修正 WAM 训练目标与控制目标的错配。阅读优先级：推荐。评分为 AI 辅助判断。

资料：[arXiv 摘要](https://arxiv.org/abs/2612.06153)、[项目页及实验表](https://bofangjia.github.io/SIP/)。
