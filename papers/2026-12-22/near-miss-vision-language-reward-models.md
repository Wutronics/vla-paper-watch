# Vision-Language Reward Models Confuse Near-Misses with Successes in Robot Manipulation

## 基本信息

- 作者：Kevin Yang、Kanpat Vesessook、Aaron Zhang；Brown University、AI² Robotics。
- 首次公开：2026-12-18（arXiv v1）；2026-12-22 收录，为上次运行后新发现的论文。状态：arXiv 预印本；作者标注 ICLR 2027 已录用，但本次未取得会议官方录用决定，故不作为已录用记录。
- [论文](https://arxiv.org/abs/2612.30279) · [项目页](https://nearmiss-eval.github.io/) · [代码与结果](https://github.com/Keviny2007/nearmiss)。

## 研究问题

机器人视觉语言奖励模型常在明显失败上评测，而真实筛选已较成熟策略的候选轨迹时，失败往往只差几厘米。该研究检验奖励模型是否能可靠区分成功与这种临界失败。

## 核心方法

在每个仿真实例中二分搜索任务成功边界，据此生成越界少许的 near-miss、明显失败和扰动后仍成功的对照轨迹。比较 13 种奖励评判器的 AUROC 和 best-of-3 轨迹选择，再用 OpenVLA 自然失败、人类盲评、第二仿真器及微调实验检验结论边界。

## 实验与主要结果

- 四个 LIBERO 套件中，所有通过功能筛查的评判器在 near-miss 上均弱于明显失败；前三个单阶段套件的 best-of-3 随机选择优势平均损失 46%、61%、30%。
- 在 LIBERO-Object 与 Goal 的同帧盲评，人类 near-miss AUROC 为 0.99、0.98，功能性本地评判器平均为 0.64、0.66；OpenVLA 自身失败与 Meta-World 扩展实验也复现相关缺口。
- 公开代码、逐轨迹评分和可生成论文数字的脚本，便于复核；所有机器人实验均在仿真完成，LIBERO-Spatial 的 near-miss 接近可见性边界。

## 研究价值

为 VLA 后训练与在线轨迹筛选提供更贴近部署难点的奖励模型评估：应单独报告临界失败辨识率及任务差异，不能只看总体成功/失败分类。

## 局限与待验证点

无真实机器人验证；边界搜索依赖仿真成功判据，真实接触任务更难定义。部分临界失败本身难以从输入画面看出；对未见任务套件的微调迁移不稳定。

## 综合质量评价

- AI 评分：85/100（创新 22/25，实验 24/25，VLA 价值 19/20，真机与泛化 10/20，可复现 10/10）。
- 依据：跨评判器、对照失败、人类盲评、第二仿真器及完整开放结果支持结论；缺少真机降低外推强度。推荐理由：揭示奖励模型在高质量策略筛选中的关键盲点。阅读优先级：推荐。评分为 AI 辅助研究判断。

资料：[arXiv 原文 HTML](https://arxiv.org/html/2612.30279)、[作者代码仓库](https://github.com/Keviny2007/nearmiss)。
