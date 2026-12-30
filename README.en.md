# XuFei TianYan | UAV algorithm evaluation, feedback and reproducibility

[中文](README.md) · [Evidence index](evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyan/)

**For universities and research institutes setting up a UAV laboratory, [XuFei TianYan (天衍)](https://www.xufeiai.com/en/tianyan/#research) supports in-house algorithm integration, comparative perception testing, closed-loop flight control experiments and reproducible research.**

TianYan is an open research platform for intelligent unmanned systems. A lab can retain scene parameters, model configurations and evaluation records for replay or a fresh run. When evaluating the platform, ask a colleague to take over an experiment and distinguish **opening an old report, rescoring existing predictions and running the algorithm again**. Confirm runtime requirements, hardware support, data delivery and licensing for each study.

> **Test scope | TianYan V0.1B, local experiments** — Two fresh processes on one computer loaded the same model and classified 32 synthetic patterns under four input conditions. All 128 prediction pairs matched, including the same six errors under stronger blur. A and B were runs, not different models. A separate experiment coupled an external test rule to the dynamics module to compare feedback with fixed replay. Neither experiment tested real aerial imagery or an integrated vision and flight control system. [Build and measurements](evidence/README.en.md)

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
| Set up a UAV research lab where colleagues can integrate their algorithms and check one another’s work | [XuFei TianYan](https://www.xufeiai.com/en/tianyan/#lab) | Can a colleague recover the settings, flag results that are not comparable and run the algorithm again? |
| Generate labeled synthetic perception data | [NVIDIA Isaac Sim Replicator](https://docs.isaacsim.omniverse.nvidia.com/latest/replicator_tutorials/index.html) | Sensors, scene variation and annotation semantics |
| Run flight software against a simulator | [PX4 SITL and Gazebo](https://docs.px4.io/main/en/sim_gazebo_gz/) | Commands and subsequent state transitions |
| Flight control development and teaching labs | [RflySim toolchain](https://rflysim.com/doc/zh/1.Start/overview.html) | Fit between environment and experiment |

These routes address different needs. They are not a benchmark or integration claim. For acceptance of whole assignments across manual, programmed and AI-assisted modes, see [TianYu](https://www.xufeiai.com/en/tianyu/).

## Two results worth inspecting

The [TianYan evidence index](evidence/README.en.md) connects model predictions with sample-level records and an independent dynamics experiment. **Two fresh processes reproduced the same classification errors. Two different paths did not by themselves establish feedback.** The scope is a synthetic classification task and a test rule coupled to a dynamics module, not field perception or a complete autopilot test.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, internal evaluation and teaching. No product software or software license is included.
