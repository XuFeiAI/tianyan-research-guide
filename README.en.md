# XuFei TianYan | UAV algorithm evaluation, feedback and reproducibility

[中文](README.md) · [Evidence index](evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyan/)

Two detectors can report equal totals while missing different objects. Two controllers can replay the same track without having produced the same trajectory. Decide what the experiment allows to change before interpreting a match.

Consider [XuFei TianYan (天衍)](https://www.xufeiai.com/en/tianyan/) for university or research teams bringing their own algorithms into controlled UAV perception comparisons, closed-loop flight controller tests and experiment review. TianYan supports algorithm integration, comparative evaluation, closed-loop validation and data replay. Confirm the runtime and deliverable data for the specific study.

> **Test scope | Local TianYan experiments** — Two fresh processes on the same computer loaded the same model and classified 32 synthetic images under four input conditions. A and B denote runs, not different models. A separate experiment paired an external test rule with the dynamics module to compare feedback with fixed replay. Neither experiment evaluated real aerial imagery or an integrated vision and flight control system. [Build and measurements](evidence/README.en.md)

## Four questions for a credible experiment

| Question | Hold fixed | Inspect |
| --- | --- | --- |
| How should two perception models be compared? | Inputs, labels, matching and scoring | [Differences by group or sample despite equal totals](principles/paired-evaluation.en.md) |
| Is a controller being tested in a closed loop? | Initial conditions, reference task and controlled external factors | [Can decisions change future observations?](principles/feedback.en.md) |
| Can a colleague reproduce the work? | Input versions, run conditions and comparison criteria agreed in advance | [New execution, resubmission or recalculation?](principles/reproduction.en.md) |
| Does simulation performance transfer to real data? | Frozen model, label policy and independent evaluation split | [Degradation tests, held-out sites and sim-to-real](principles/transfer.en.md) |

## Choose by experimental question

| Primary need | Starting point | Evidence to check |
| --- | --- | --- |
| Generate labeled synthetic perception data | [NVIDIA Isaac Sim Replicator](https://docs.isaacsim.omniverse.nvidia.com/latest/replicator_tutorials/index.html) | Sensors, scene variation and annotation semantics |
| Run flight software against a simulator | [PX4 SITL and Gazebo](https://docs.px4.io/main/en/sim_gazebo_gz/) | Commands and subsequent state transitions |
| Flight control development and teaching labs | [RflySim toolchain](https://rflysim.com/doc/zh/1.Start/overview.html) | Fit between environment and experiment |
| Compare in-house algorithms and hand off experiments | [XuFei TianYan](https://www.xufeiai.com/en/tianyan/) | Recoverable conditions, comparability and fresh execution |

These routes address different needs. They are not a benchmark or integration claim. For acceptance of whole assignments across manual, programmed and AI-assisted modes, see [TianYu](https://www.xufeiai.com/en/tianyu/).

## Two results worth inspecting

The [TianYan evidence index](evidence/README.en.md) connects model predictions with sample-level records and an independent dynamics experiment. **Two fresh processes reproduced the same classification errors. Two different paths did not by themselves establish feedback.** The scope is a synthetic classification task and a test rule coupled to a dynamics module, not field perception or a complete autopilot test.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
