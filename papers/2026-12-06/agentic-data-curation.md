# Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

## 基本信息

- 作者：Xinyue Zhu、Shuangyu Xie、Kaiyuan Chen、Uksang Yoo、Yuke Zhu、Linxi Fan、Spencer Huang、Ken Goldberg；UC Berkeley、NVIDIA。
- 首次公开：2026-12-03（arXiv v1；代码于 12-02 初次发布）；状态：arXiv 预印本，未确认会议录用。
- [论文](https://arxiv.org/abs/2612.06252) · [项目页](https://xinyuezhu.com/agentic-data-curation/) · [代码](https://github.com/XinyueZhuXY/agentic-data-curation)

## 研究问题

模拟器中的特权教师可以高成功率完成任务，但学生策略模仿其演示后常表现很差。演示含停顿、模糊策略或缺少纠错状态，单纯增加数量难以消除教师与学生差距。

## 核心方法

编码代理循环编写特权教师程序、生成演示、训练学生策略、分析闭环失败并修改程序、数据采集和训练配方。它可加入动作扰动和状态扰动以生成恢复样本。关键评价目标是学生的留出场景成功率，而非教师自身的成功率；策略架构和训练算法保持固定。

## 实验与主要结果

- 九个基准共 25 项任务。11 个单任务的学生平均成功率从采用公开基准数据与配方的 34.5% 升至 98.0%，接近特权代码的 99.1%；每项单任务用 200 个留出场景评价。
- 多任务 SmolVLA 在 LIBERO-Long 十项任务从 71.4% 升至 93.6%；π0.5 在 RoboTwin 2.0 五项任务从 47.6% 升至 96.8%。
- 两项真机双臂任务仅用模拟数据训练，分别成功 20/20 与 19/20 次。真机样本规模仍较小。

## 研究价值

表明 VLA 性能瓶颈可能来自演示数据的可学习性，而非模型容量；将闭环评测反馈直接用于教师和数据修订。开放提示模板、代码、数据与检查点，适合研究数据效率与 Sim-to-Real。

## 局限与待验证点

依赖可访问真实状态的仿真环境和任务适配器；真实机器人仅两项任务、各 20 次。多轮自动实验的计算成本、迁移到非结构化真实环境的能力仍待验证。

## 综合质量评价

- AI 评分：89/100（创新 23/25，实验 23/25，VLA 价值 18/20，真机与泛化 17/20，可复现 8/10）。
- 依据：跨多种策略及基准、留出场景和真机迁移证据充分；真机任务数量有限。推荐理由：系统性缩小教师与学生性能差距。阅读优先级：推荐。评分为 AI 辅助判断。

资料：[原文 HTML](https://arxiv.org/html/2612.06252)、[项目页](https://xinyuezhu.com/agentic-data-curation/)。
