# Course Outline: VLN and RL Navigation for AMR

## 1. Audience

This SEP research project is designed for undergraduate students interested in robotics, artificial intelligence, embodied AI, computer vision, natural language processing, or reinforcement learning.

The project is suitable for students who want to learn how a robot can connect language, perception, decision making, and motion.

## 2. Prerequisites

Students are expected to have:

- basic Python programming skills;
- basic linear algebra and probability knowledge;
- some experience with Linux terminal commands;
- willingness to read papers and debug software environments.

Helpful but not required:

- introductory machine learning;
- basic reinforcement learning;
- ROS 2 or robotics simulation experience;
- PyTorch experience.

## 3. Learning Outcomes

By the end of the project, students should be able to:

1. Explain the difference between VLN, PointNav, ObjectNav, and RL-based navigation.
2. Reproduce one baseline in a simulator or benchmark environment.
3. Evaluate navigation with appropriate metrics such as Success Rate, SPL, Navigation Error, collision rate, and path efficiency.
4. Analyze failures using visual, language, and trajectory evidence.
5. Design one focused improvement and compare it fairly with the baseline.
6. Present a reproducible research story in a final report and demo.

## 4. Research Tracks

| Track | Main question | Typical tools |
|---|---|---|
| Vision-Language Navigation | Can an agent follow natural-language route instructions? | R2R, RxR, VLN-CE, Matterport3D, Habitat |
| End-to-End RL Navigation | Can a policy learn navigation actions from observations and rewards? | Habitat PointNav, ObjectNav, PyTorch RL baselines |
| AMR Integration | How can high-level navigation decisions become executable robot goals? | ROS 2 Nav2, waypoints, simulator interfaces |

Students should choose one primary track. Cross-track integration is encouraged only after a baseline runs.

## 5. Eight-Week Plan

| Week | Focus | Deliverable |
|---|---|---|
| 1 | Environment setup and baseline selection | smoke-test evidence |
| 2 | Literature and benchmark understanding | reading notes and concept map |
| 3 | Baseline reproduction | command log and validation metrics |
| 4 | Simulator / AMR interface study | trajectory visualization or demo clip |
| 5 | Training, tuning, or reward design | experiment table |
| 6 | Failure diagnosis | failure taxonomy and case studies |
| 7 | Focused improvement | baseline vs improved comparison |
| 8 | Final integration | report, slides, demo video, reproducibility package |

## 6. Assessment Guidance

This is a self-paced research project rather than a formal lecture course. Suggested assessment weights:

- 25% weekly progress and evidence;
- 25% reproducibility and engineering quality;
- 20% failure analysis depth;
- 30% final report, demo, and technical explanation.

## 7. Final Submission

The final package should include:

- source code or reproducible scripts;
- environment and dependency notes;
- experiment configs and random seeds;
- baseline and improved results;
- trajectory screenshots or demo clips;
- failure analysis;
- final report and 5-8 minute presentation video.

## 8. Recommended First Step

Start from [SOTA and demo references](sota_demo_references.md), choose one baseline stack, and complete [Week 1 Lab](../labs/week01_setup.md). A small working baseline is the foundation of the whole project.
