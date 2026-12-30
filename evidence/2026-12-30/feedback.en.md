# TianYan V0.1B | A state change is not proof of feedback

[中文](feedback.md) · [TianYan overview](../../README.en.md) · [Evidence index](../../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyan/)

**XuFei · 2026-12-30 · Local dynamics-module experiment.** This experiment combines the TianYan dynamics module with a simple rule supplied by the test. It does not evaluate a full autopilot, an external controller integration or hardware in the loop.

## Separate the evolving state from the observed state

We recorded a baseline in which a decision rule read simulated vertical speed. In two fresh instances we changed the input once at the same point. Both instances kept evolving. Only the source of the observations given to the rule differed.

- **Fixed replay:** the rule continued to read the baseline observations, regardless of its own simulated velocity.
- **Feedback:** the rule read the current simulated state. A new observation could, but did not have to, change the next decision immediately.

We repeated the pair at three prespecified intervention points, resetting each time. A separate unperturbed run checked restoration for each pair. The manually changed action was excluded when comparing subsequent decisions.

| Observation | Fixed replay | Feedback |
| --- | --- | --- |
| Did simulated state depart from baseline after the change? | All three | All three |
| Was the next observation seen by the rule different? | None | All three |
| Did the rule itself issue a different action later? | None | All three |
| Did a new unperturbed run reproduce the baseline? | All three shared controls | Same shared controls |

**The simulated trajectory changed even in the fixed-replay arm.** Diverging paths show that the intervention had an effect. Evidence of feedback also requires a connection to the next observation consumed and a subsequent decision.

Two fresh processes on the same computer agreed on the checked sequences. These are three selected conditions, not a performance estimate. No inference follows about controller quality, physical sensors or real flight safety.

[Feedback and replay](../../principles/feedback.en.md) · [Separate perception experiment](README.en.md)

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
