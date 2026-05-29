# VLN / AMR Navigation Datasets and Metrics

## 1. Recommended Datasets

| Dataset / Benchmark | Best for | Notes |
|---|---|---|
| [R2R](https://openaccess.thecvf.com/content_cvpr_2018/html/Anderson_Vision-and-Language_Navigation_Interpreting_CVPR_2018_paper.html) | first VLN reproduction | Classic indoor instruction-following benchmark. |
| R4R | longer instruction-following routes | Good after students understand R2R. |
| [RxR](https://arxiv.org/abs/2010.07954) | multilingual VLN | Useful for language-rich or multilingual analysis. |
| [VLN-CE](https://jacobkrantz.github.io/vlnce/) | continuous-environment VLN | Closer to robot motion than graph-only navigation. |
| Habitat PointNav / ObjectNav | RL navigation without language | Good starter tasks for the end-to-end RL track. |

中文说明：

- **R2R**：经典室内视觉语言导航基准，适合作为第一个复现目标。
- **R4R**：路径和指令更长，适合进阶误差分析。
- **RxR**：多语言、大规模路线描述，适合做语言泛化分析。
- **VLN-CE**：连续环境中的 VLN，更接近真实机器人动作空间。
- **PointNav / ObjectNav**：不含语言的导航任务，适合强化学习导航方向先跑通训练流程。

## 2. Core VLN Metrics

| Metric | Meaning | Why it matters |
|---|---|---|
| Success Rate (SR) | percentage of episodes ending within the goal region | Main task-success measure. |
| SPL | success weighted by normalized path length | Penalizes inefficient successful paths. |
| Navigation Error (NE) | final distance to the goal | Shows how close failed runs are. |
| Oracle Success Rate | whether any point on the path reaches the goal | Useful for separating stopping errors from path errors. |
| Path Length | total distance traveled | Helps diagnose loops and inefficient policies. |

中文说明：

- **成功率 SR**：是否到达目标区域，是最核心指标。
- **SPL**：同时考虑成功与路径效率。
- **导航误差 NE**：终点距离目标多远。
- **Oracle Success Rate**：路径中是否曾经经过目标附近，用于判断是否是停止动作问题。
- **路径长度**：用于发现绕路、循环、震荡等行为。

## 3. RL Navigation Metrics

For the end-to-end AMR navigation track, report:

- success rate;
- episode return;
- collision rate;
- average path length;
- shortest-path ratio or path efficiency;
- training curve across seeds;
- qualitative rollouts.

中文要求：

强化学习导航方向至少报告成功率、回合奖励、碰撞率、平均路径长度、路径效率、不同随机种子的训练曲线，以及若干可视化轨迹。

## 4. Minimum Reporting Standard

Each team must include:

1. Exact dataset split or simulator task.
2. Environment and dependency versions.
3. Evaluation command and random seed.
4. SR, SPL, NE for VLN; or success, reward, collision rate for RL navigation.
5. At least 3 successful and 3 failed cases.
6. One error taxonomy, for example:
   - language misunderstanding;
   - visual grounding failure;
   - wrong action or planner decision;
   - stopping error;
   - simulator or data issue.

中文最低要求：

每组必须写清楚数据划分、环境版本、运行命令、随机种子、核心指标、成功与失败案例，并给出一份错误分类分析。不要只给一个最终数字。
