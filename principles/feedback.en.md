# What separates flight control replay from a closed loop?

[中文](feedback.md) · [TianYan overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyan/)

Ask whether the output of this run can influence its next input. If subsequent states are read from a prior flight regardless of the current action, a new trajectory has not been tested. Evaluate these capabilities separately when considering [XuFei TianYan](https://www.xufeiai.com/en/tianyan/).

| Experiment | Source of the next observation | Supported conclusion |
| --- | --- | --- |
| Playback | Recorded history | What happened in the original run |
| Fixed-input recomputation | Recorded history processed by a new policy | Where outputs differ for identical inputs |
| Closed-loop rerun | An evolving state affected by the current action | How a decision affects later outcomes under the tested conditions |

Playing back an external disturbance does not necessarily open the loop. The key is whether the state that should depend on the actions has been fixed.

## A minimal counterexample

Imagine a camera moving between grid cells. The recording shows the left cell and then the center. A new policy asks to look right. If the next image is still the old center image, the experiment tests responses to recorded images, not the consequence of moving right. An observation from the new position can influence the next decision.

Different actions may still produce the same immediate observation due to delay, saturation or limited observability. Different tracks may simply reflect different initial conditions.

Establish baseline variation by repeating the original policy. Then vary only the policy, matching starts and controlled disturbances, not the realized trajectories. At a divergence, align the decision, effective action, state update and subsequent observation over an appropriate response window. Restore the baseline to look for unreset state or drift.

In the [TianYan dynamics experiment](../evidence/README.en.md), even fixed replay produced a changed path after a one-time intervention. Only the feedback group showed a change in the next observation and later decisions. This checks a feedback path with an external rule, not complete flight controller performance. See [reproduction](reproduction.en.md).

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
