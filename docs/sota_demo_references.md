# SOTA, Demo, and Starter References

This page is a practical launchpad for SEP students working on Vision-Language Navigation (VLN) or reinforcement-learning navigation for an Autonomous Mobile Robot (AMR).

The recommended strategy is simple: pick one stack, reproduce one baseline, then improve one component with careful evaluation.

---

## 1. First Reading Path

Read in this order if you are new to the area:

1. **R2R benchmark:** [Vision-and-Language Navigation: Interpreting Visually-Grounded Navigation Instructions in Real Environments](https://openaccess.thecvf.com/content_cvpr_2018/html/Anderson_Vision-and-Language_Navigation_Interpreting_CVPR_2018_paper.html)  
   The classic benchmark that made instruction-following navigation concrete and measurable.

2. **Speaker-Follower:** [Speaker-Follower Models for Vision-and-Language Navigation](https://arxiv.org/abs/1806.02724)  
   A strong early baseline with data augmentation and pragmatic training ideas.

3. **PREVALENT:** [PREVALENT: Learning Representations for Vision and Language Navigation](https://arxiv.org/abs/2001.10266)  
   Useful for understanding pretraining and representation learning in VLN.

4. **RxR:** [Room-Across-Room: Multilingual Vision-and-Language Navigation](https://arxiv.org/abs/2010.07954)  
   Important if you care about multilingual or richer instruction descriptions.

5. **VLN-CE:** [Vision-and-Language Navigation in Continuous Environments](https://arxiv.org/abs/2004.02857)  
   Bridges graph-based VLN benchmarks and more realistic continuous navigation.

## 2. Starter Code and Platforms

| Resource | Use it for | Notes |
|---|---|---|
| [Matterport3D Simulator](https://github.com/peteanderson80/Matterport3DSimulator) | R2R-style navigation and panoramas | Classic VLN environment. Good for understanding benchmark conventions. |
| [R2R EnvDrop](https://github.com/airsplay/R2R-EnvDrop) | Reproducing R2R baselines | Useful as a historical baseline, but check dependencies carefully. |
| [Habitat-Lab](https://github.com/facebookresearch/habitat-lab) | Embodied AI simulation | Strong choice for RL navigation and continuous environments. |
| [Habitat-Sim](https://github.com/facebookresearch/habitat-sim) | 3D simulation backend | Often used with Habitat-Lab. |
| [VLN-CE project](https://jacobkrantz.github.io/vlnce/) | Continuous VLN benchmark and demos | Recommended if you want a more robot-like action space. |
| [ROS 2 Nav2](https://github.com/ros-navigation/navigation2) | AMR-side navigation integration | Useful for connecting high-level goals to robot navigation. |

## 3. Datasets and Benchmarks

- **R2R:** short indoor route instructions in Matterport3D environments.
- **R4R:** longer routes and more complex language, derived from R2R-style paths.
- **RxR:** multilingual, larger-scale route instructions.
- **VLN-CE:** continuous navigation version of VLN tasks in Habitat.
- **PointNav / ObjectNav:** useful for the RL navigation track before adding language.

See [Datasets and metrics](datasets_metrics_bilingual.md) for reporting requirements.

## 4. Videos and Demos

GitHub README files do not support YouTube iframe playback reliably. For direct playback, enable GitHub Pages for [`media.html`](media.html), or open these links directly:

| Type | Link | Why watch it |
|---|---|---|
| Paper video | [CVPR 2018 R2R / VLN video](https://www.youtube.com/watch?v=Jl1NeziAHFY) | Shows the original task motivation and examples. |
| Project demo | [VLN-CE project page](https://jacobkrantz.github.io/vlnce/) | Shows continuous-environment navigation examples. |
| Simulator overview | [AI Habitat](https://aihabitat.org/) | Helps students understand what the simulation stack provides. |

## 5. Suggested Baseline Choices

Choose one of the following:

1. **R2R reproduction path**  
   Use Matterport3D-style tooling and reproduce an existing R2R baseline. Best for students who want to focus on language-grounding and benchmark metrics.

2. **Habitat RL navigation path**  
   Start with PointNav or ObjectNav in Habitat, then connect ideas to AMR navigation. Best for students who want reinforcement learning and control.

3. **VLN-CE path**  
   Use continuous navigation to study the gap between benchmark action spaces and physical robot motion. Best for students who want a more robotics-facing project.

## 6. Minimum Implementation Goal

A project is acceptable only when it includes:

- a runnable baseline command;
- a documented environment;
- a validation metric table;
- at least 3 success and 3 failure cases;
- one focused improvement or ablation;
- a short explanation of what did not work.

## 7. Search Keywords

Useful keywords for further reading:

- `Vision-Language Navigation R2R`
- `VLN-CE Habitat`
- `RxR multilingual VLN`
- `embodied AI navigation benchmark`
- `Habitat PointNav reinforcement learning`
- `ROS 2 Nav2 autonomous mobile robot`

Avoid downloading many repositories at once. A smaller stack that runs is better than five impressive repos that never execute.
