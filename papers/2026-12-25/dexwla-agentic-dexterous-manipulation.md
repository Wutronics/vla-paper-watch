# DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

## 基本信息

- 作者：Sharpa 团队（Shuai Chen、Yiming Chen、Yiyang Chen、Zhongxi Chen、Zhijie Deng、Xiaoyang Du、Haotian He、Xiao Huang、Jiachun Jin、Jiacheng Li、Yaping Li、Zhanhui Lin、Xiangcheng Liu、Zhihong Liu、Haonan Wang、Yiqing Wang、Xiaoqian Wu、Ziheng Xi、Xiao Xia、Wei Xiao、Congsheng Xu、Yi Yang、Mingzhe Ye、Wenchao Yue、Qi Zhang、Zhisheng Zheng、Jianbo Zhou、Zetong Zhou）；Sharpa Robotics、上海交通大学。
- 首次公开：2026-12-21（arXiv v1；2026-12-23 更新至 v2）。2026-12-25 收录，属于上次成功运行后新发现的较早论文。
- 状态：arXiv 预印本；未核实到正式会议或期刊录用。
- [论文](https://arxiv.org/abs/2612.35449) · [项目页](https://dexwla.github.io/)（目前仅有预告页）；未见公开代码。

## 研究问题

通用视觉语言模型适合语义规划，但直接输出高自由度灵巧手动作时推理慢、反馈不足。论文研究如何把语言指令、人体第一视角视频、机器人轨迹和触觉示教整合为能实时闭环控制的灵巧操作模型。

## 核心方法

双层系统用通用 VLM 处理语义意图，以 DexWLA 执行反应式物理控制；后者结合视觉语言骨干和流匹配动作专家，并用语言、视觉、触觉及三维几何的辅助世界监督训练。数据管线统一约 3.2 万小时第一视角视频、2800 小时跨机器人轨迹与 2400 小时 Sharpa 视觉触觉示教；视觉提示和多粒度语言描述加强指令跟随。上层代理通过提示与批评器支持用户打断后的恢复。

## 实验与主要结果

- 仿真 MoMaInf Kitchen10 在 1000 次闭环测试中成功率 59.5%，强基线 SageVLA-A2 为 54.9%；论文另测试 Bench2Dex、DexJoCo、RoboCasa-GR1。
- Sharpa North 真机无需任务专门微调的 10 项任务共 65/100 次成功，运行频率 25 Hz；其中抽纸 1/10、放入抽屉 2/10，说明任务差异明显。
- 六项接触操作真机比较使用合计 1774 条示教、每策略每任务 20 次试验；DexWLA 平均 69.2%，π0.5 为 50.8%，GR00T N1.7 为 47.5%。擦碗任务固定 50 条遥操作轨迹时，增加第一视角视频使未见碗成功率从 55% 升至 80%。
- 上层代理的拼图扰动恢复实验报告 92.1% 完成率，Code as Policy 为 55.6%；该数字来自受控拼图设置，不能外推为开放环境通用成功率。

## 研究价值

提供了将大规模人体视频、跨机器人数据与触觉专门训练汇入 VLA 的完整系统实例，且有多基准、强基线及真机数据。值得重点阅读数据统一、触觉条件控制和分层代理接口。

## 局限与待验证点

训练数据和模型尚未公开，项目页目前仅为预告，独立复现成本高。真机主要集中单一 Sharpa 平台；零样本测试每任务仅 10 次，部分任务成功率较低。上层代理与底层模型贡献的拆分及跨硬件部署仍需进一步验证。

## 综合质量评价

- AI 评分：91/100（技术创新 24/25，实验严谨 23/25，VLA 价值 20/20，真机与泛化 19/20，可复现性 5/10）。
- 依据：异构数据与多模态监督有完整方法描述；多仿真基准、强基线、真机接触实验和数据规模消融支持核心结论。未公开代码及大规模数据限制复现。
- 推荐理由：对灵巧 VLA 的训练规模、实时控制和代理协同同时提供实证。阅读优先级：强烈推荐。评分为 AI 辅助研究判断。

资料：[arXiv 原文 HTML](https://arxiv.org/html/2612.35449)。
