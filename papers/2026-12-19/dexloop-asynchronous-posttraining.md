# DexLoop: A Scalable, Generalizable, Asynchronous Learning System for Real-World Robot Post-Training

## 基本信息

- 作者：Long Yang、Xiaohang Shi、Xianchi Deng、Chao Wang、Siyu Zhang、Biao Wang、Zhiyu Duan、Ze Yu、Botao Liu、Kangjun Guo、Jie Zhao、Kai Liu、Bin Xie、Tiancai Wang；Dexmal 团队。
- arXiv 首次公开：2026-12-17。状态：arXiv 预印本，未核实到正式录用。
- [论文](https://arxiv.org/abs/2612.29272) · [项目页](https://dexmal.github.io/dexloop/)；未核实到公开代码。

## 研究问题

真机 VLA 后训练受机器人时长、人工接管和离线收集—训练—部署循环限制。随着机器人数量增加，策略更新、通信延迟和单机故障也会影响持续学习。

## 核心方法

DexLoop 把机器人边缘端的实时执行、人类接管、轨迹回传与云端训练解耦，建立异步 rollout–learner 流程；边缘端保持局部控制，云端从自主尝试与人工纠正中更新策略。系统还采用质量条件回放、实时动作块处理和多机器人共享经验。

## 实验与主要结果

- Dexmal Mirror 真机单任务后训练：RoboChallenge Table30 V2 的 10 项任务平均自主成功率 95.0%，完整 16 项任务为 93.1%。这是同平台任务集，并非跨本体泛化。
- 三项任务的同硬件、同 DM0.5 初始模型工作流比较中，DexLoop 每项 4 小时，迭代 SFT + HG-DAgger 为 15.5–33 小时；最终成功率分别高 10–25 个百分点。每种工作流每任务只做一次训练，终点评估各 20 次。
- 四台机器人共享 π0.5 训练后，未参与训练但同本体机器人达 8/10；四任务共享 DM0.5 在训练机器人平均 87.5%、同本体保留机器人 81.25%。16 机器人及故障注入测试表明云端训练可继续运行。

## 研究价值

提供可落地的真机 VLA 持续后训练系统证据，尤其是人工时间、端到端周转、同本体迁移和多机稳定性，而不只报告静态成功率。

## 局限与待验证点

实验限 Dexmal Mirror 本体；未见物体成功只作定性说明，跨本体未测。人工接管质量影响结果，长时间任务扩展仅测试一次从四到八任务；代码未核实公开。

## 综合质量评价

- AI 评分：84/100（创新 20/25，实验 21/25，VLA 价值 18/20，真机与泛化 19/20，可复现 6/10）。
- 依据：16 项真机任务、工作流强对照、同本体迁移及 16 机器人系统测试支持系统价值；单次训练和未开源限制评分。推荐理由：给出 VLA 真机持续学习的时间与规模证据。阅读优先级：推荐。评分为 AI 辅助研究判断。

资料：[arXiv 原文 HTML](https://arxiv.org/html/2612.29272)、[作者项目页](https://dexmal.github.io/dexloop/)。
