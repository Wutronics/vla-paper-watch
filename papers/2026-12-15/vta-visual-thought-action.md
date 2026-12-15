# Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation

## 基本信息

- 作者：Juncheng Mu、Chengyu Bai、Longfei Li、Chenxiao Zhang、Youliang Zhang、Shaoting Qiao、Heyuan Yao、Hao Luo、Zhilong Zhang、Guanghao Li、Shanghang Zhang、Boyi Li、Huazhe Xu、Qian Wang；机构包括字节跳动 Seed、清华大学、北京大学等。
- arXiv 首次公开：2026-12-11。状态：arXiv 预印本，未核实到正式录用。
- [论文](https://arxiv.org/abs/2612.19032) · [项目页](https://visual-thought-action-model.github.io/)；未核实到公开代码。

## 研究问题

视频基础模型具备丰富的视觉操作先验，但生成“看起来正确”的动作视频并不等于能在机器人上闭环完成任务。直接让大型视频模型逐步控制机器人又会带来明显延迟。

## 核心方法

VTA 把指令拆成语义子任务，让视频模型生成每个事件的“视觉思维”；逆动力学模型把视频计划压缩为动作关联记忆，VLA 专家读取该记忆进行高频反馈控制。规划和执行分用不同时间尺度，并可复用视觉思维生成奖励信号及合成示教。

## 实验与主要结果

- 约 20 小时目标机器人适配后，视频指令遵循诊断达到 88.13%；这是视频层指标，不能等同于机器人任务成功率。
- RoboTwin 2.0 的 50 项 Clean-to-Random 任务成功率 83.80%，最接近的表中对照 Qwen-RobotManip-Context 为 69.40%。
- AgileX NERO 真机五项未见任务、每项 20 次试验，平均成功率 81%；对比 π0.5 为 14%。与直接智能体控制相比，论文报告 81% 对 84%，但直接控制仅每项 5 次试验；25 秒对约 15 分钟的时延比较也受该协议差异影响。
- 论文另有强化学习与合成数据实验；部分任务仍失败，说明视频计划到可执行动作的转换尚不稳定。

## 研究价值

提供把通用视频先验转化为可执行 VLA 控制的清晰接口，尤其适合研究少量机器人数据适配、跨场景泛化和执行效率。

## 局限与待验证点

尚未核实公开代码；真机任务数有限，且部分比较的试验次数不同。视觉计划缺少显式触觉和力反馈，精细接触操作的收益待验证。

## 综合质量评价

- AI 评分：88/100（创新 23/25，实验 23/25，VLA 价值 19/20，真机与泛化 18/20，可复现 5/10）。
- 依据：视频规划、逆动力学编译和闭环 VLA 的接口清楚，跨 50 项仿真任务与真机有量化结果；代码与比较协议限制可复核性。推荐理由：验证视频基础模型的视觉先验可在有限适配数据下支持机器人控制。阅读优先级：推荐。评分为 AI 辅助研究判断。

资料：[arXiv 原文 HTML](https://arxiv.org/html/2612.19032)、[作者项目页](https://visual-thought-action-model.github.io/)。
