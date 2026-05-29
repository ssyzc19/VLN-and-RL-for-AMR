# Vision-Language Navigation and RL Navigation for AMR

Undergraduate SEP summer research project hub for language-guided and learning-based mobile robot navigation.

[SEP background](https://www.nottingham.edu.cn/en/press-release/news-article.aspx?id=0e3d7273-3589-49d2-97db-05fc07893909&language=en-GB) | [English outline](docs/course_outline_en.md) | [中文大纲](docs/course_outline_zh.md) | [Datasets and metrics](docs/datasets_metrics_bilingual.md) | [References](docs/sota_demo_references.md) | [Week 1 lab](labs/week01_setup.md)

---

## Project Brief

This repository supports two undergraduate research topics:

1. **Vision-Language Navigation for an AMR**  
   Build a mobile robot navigation pipeline that follows natural-language instructions such as "go to the lab entrance, then turn left at the blue poster".

2. **End-to-End Navigation for an AMR with Reinforcement Learning**  
   Train a policy that maps observations to navigation actions and study how reward design, state representation, and evaluation affect performance.

Both topics sit at the intersection of embodied AI, robotics, and machine learning. Students are not expected to solve the whole field. The goal is to learn how to read a research problem, reproduce a baseline, measure it honestly, and make one well-supported improvement.

## What Students Will Build

By the end of the project, each team should have a small but reproducible research package:

- a selected simulator or benchmark environment;
- one working baseline run;
- evaluation metrics and logs;
- at least one improvement attempt;
- failure cases with screenshots, trajectories, or short clips;
- a final report and 5-8 minute demo video.

The emphasis is on evidence, not hype: a modest baseline with clean evaluation is much more valuable than an impressive claim that cannot be reproduced.

## Recommended Tracks

| Track | Best for students interested in | Suggested first baseline |
|---|---|---|
| VLN for AMR | language, perception, embodied AI, instruction following | R2R / RxR / VLN-CE reference pipeline |
| RL Navigation for AMR | reinforcement learning, robot control, reward design | Habitat PointNav / simple grid or continuous navigation task |
| Integration study | connecting high-level instructions to low-level motion | VLN output plus ROS 2 Nav2-style goal execution |

Students may choose one primary track. A strong project does not need to cover all three.

## Start Here

1. Read the [English outline](docs/course_outline_en.md) or [中文大纲](docs/course_outline_zh.md).
2. Read [Datasets and metrics](docs/datasets_metrics_bilingual.md) before choosing a baseline.
3. Browse [SOTA and demo references](docs/sota_demo_references.md) and pick one reproducible starter stack.
4. Complete [Week 1 setup](labs/week01_setup.md) and submit the [Week 1 checkpoint](checklists/week01_checkpoint.md).
5. Keep all commands, configs, seeds, errors, and screenshots. These are research evidence, not administrative paperwork.

## Core Research Questions

Good SEP projects can be framed around one focused question:

- Can a baseline VLN agent follow short indoor instructions reliably?
- Which failure mode dominates: language grounding, visual recognition, path planning, or action execution?
- Does adding memory, waypoint prediction, or auxiliary supervision improve success rate?
- In RL navigation, how do reward shaping and observation design change learning stability?
- How can a language-level route instruction be converted into waypoints for a real AMR stack?

## Evaluation Minimum

Every team should report:

- **VLN metrics:** Success Rate, SPL, Navigation Error, and path length.
- **RL navigation metrics:** success rate, episode reward, collision rate, path efficiency, and training stability.
- **Evidence:** at least 3 successful cases and 3 failed cases.
- **Reproducibility:** environment, command, config, seed, checkpoint, and exact evaluation split.

## Suggested 8-Week Roadmap

| Week | Theme | Deliverable |
|---|---|---|
| 1 | Environment and research setup | setup checklist, smoke-test evidence |
| 2 | VLN / RL navigation literature | reading notes, concept map |
| 3 | Baseline reproduction | command log, validation metrics |
| 4 | Simulator or AMR interface study | trajectory screenshots or demo clip |
| 5 | Training, tuning, or reward design | experiment table |
| 6 | Failure analysis | error taxonomy and case study |
| 7 | Focused improvement | fair comparison with baseline |
| 8 | Final integration | report, slides, demo video, reproducibility package |

## High-Value References

Start with these before searching broadly:

- [Room-to-Room VLN benchmark paper](https://openaccess.thecvf.com/content_cvpr_2018/html/Anderson_Vision-and-Language_Navigation_Interpreting_CVPR_2018_paper.html)
- [Matterport3D Simulator](https://github.com/peteanderson80/Matterport3DSimulator)
- [Habitat-Lab](https://github.com/facebookresearch/habitat-lab)
- [VLN-CE project page](https://jacobkrantz.github.io/vlnce/)
- [RxR dataset paper](https://arxiv.org/abs/2010.07954)
- [ROS 2 Nav2](https://github.com/ros-navigation/navigation2)

For a curated reading and implementation list, see [SOTA and demo references](docs/sota_demo_references.md).

## Videos and Demos

GitHub README pages do not reliably support embedded YouTube playback. Use the links below in the repository view, or enable GitHub Pages for [`docs/media.html`](docs/media.html) to play videos directly in a browser page.

- [CVPR 2018 R2R / VLN video](https://www.youtube.com/watch?v=Jl1NeziAHFY)
- [VLN-CE demo page](https://jacobkrantz.github.io/vlnce/)
- [AI Habitat project and examples](https://aihabitat.org/)

## How to Ask for Help

When asking a technical question, include the goal, environment, command, expected result, actual result, full error log, and what you already tried. Use [How to Ask Questions](docs/asking_questions.md) or the GitHub issue template.

## Final Standard

A good final project is not just a successful run. It should explain:

- what was reproduced;
- what changed;
- what improved or failed;
- why the evidence supports the conclusion;
- what the next version should test.

Engineering first. Claims must travel with data.
