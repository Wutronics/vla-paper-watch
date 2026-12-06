# LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts

## 基本信息

- 作者：Bofang Jia、Runxu He、Xinyang Song、Fengyin Ke、Jingbo Gao、Qi Zhang、Wei Xiao、Zhenyu Wu、Haichao Liu、Haoqian Wang、Shizhe Zhang、Jingsong Liang、Yingqi Zheng、Peizhi Tang、Minghui Lin、Yuquan Xue、Xiaofeng Wang、Zheng Zhu、Wanhua Li、Ziwei Wang；南洋理工大学、复旦大学、北京邮电大学、新加坡国立大学、清华大学、GigaAI。
- 首次公开：2026-12-03（arXiv v1）；状态：arXiv 预印本，未确认会议录用。
- [论文](https://arxiv.org/abs/2612.06147) · [项目页](https://bofangjia.github.io/LoopEngine/) · [代码](https://github.com/BofangJia/LoopEngine)

## 研究问题

机器人部署回放同时包含成功与失败。只模仿成功轨迹增益有限，失败轨迹的绝对质量打分又需要额外模型且噪声较大。

## 核心方法

每轮先从成功回放做自模仿，再按组内与上一轮的二值任务结果，为失败回放生成相对反馈；两阶段更新后重新部署采样。跨轮参照让当前组全成功或全失败时仍可得到比较信号，不依赖专家动作或价值模型。

## 实验与主要结果

- LIBERO 四套件平均成功率从 SFT 的 95.6% 升至 99.7%；RoboTwin 2.0 上 π0.5 从 83.65% 升至 89.34%。消融显示相对反馈、跨轮参照、两阶段优化及重新采样均有贡献。
- Franka 四项真机任务，三种种子、每种 50 次：平均成功率由 SFT 的 48.2±1.9% 升至 72.0±1.0%，高于同表 Q-Planning 的 57.8±5.3%。
- AgileX PiPER 四项任务中，π0.5 单任务平均从 70.0% 升至 95.0%；分布外物体摆放从 33.8% 升至 80.0%，每任务评价 20 次。

## 研究价值

提供无需额外评分模型的 VLA/WAM 部署后训练方案，适合利用真实回放持续改进策略；跨单任务、多任务及双平台证据较完整。

## 局限与待验证点

仍需重复部署采集回放并获得二值任务结果，真实场景的自动成功判定和采样成本尚待评估。PiPER 部分单任务评价每项仅 20 次。

## 综合质量评价

- AI 评分：89/100（创新 22/25，实验 23/25，VLA 价值 18/20，真机与泛化 18/20，可复现 8/10）。
- 依据：两种骨干、模拟基准、两套真机与充分消融支持方法贡献；在线数据成本仍是限制。推荐理由：对 VLA 持续学习有直接价值。阅读优先级：推荐。评分为 AI 辅助判断。

资料：[原文 HTML](https://arxiv.org/html/2612.06147)、[项目页](https://bofangjia.github.io/LoopEngine/)。
