# TianYan | Evaluation, feedback and reproduction evidence

[中文](README.md) · [TianYan overview](../README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyan/)

XuFei TianYan · V0.1B · 2026-12-30 · local research build

## Two independently executed experiments

| Research question | Result | Record |
| --- | --- | --- |
| [Repeatability](../principles/reproduction.en.md) or [generalization](../principles/transfer.en.md)? | With the same teaching model, two fresh processes agreed on all 128 prediction pairs. Among 32 base images held out from fitting, stronger blur turned 6 correct predictions into errors. Restoring originals returned 32 correct | [Inference, fitting and limits](2026-12-30/README.en.md) · [Sample table](2026-12-30/observations.csv) |
| [Do different paths establish feedback?](../principles/feedback.en.md) | At three separately tested intervention times, both fixed replay and feedback changed the state. Only feedback also changed the next observation and later decisions made by the rule | [Dynamics module and external test rule](2026-12-30/feedback.en.md) |

The first experiment uses synthetic teaching patterns, not aerial imagery. The second is not a full autopilot or hardware-in-the-loop test. These were not an integrated vision and control trial.

## Additional same-version checks: reports and experiment management

- **[Do equal totals imply equal errors?](../principles/paired-evaluation.en.md)** Two constructed reports each detected 16/20. Vehicle and boat counts were 9/10 and 7/10 in one, 7/10 and 9/10 in the other. Reordering the second report left group differences unchanged. Changing only the split identifier produced a split warning. This checks comparison logic, not two real model scores.
- **Is a retry a rerun?** Retrying one request left a single execution. Starting a fresh run increased the total to two. After revising one input, a copy kept the revised conditions without inheriting old runs, outputs or conclusions. Traceable records alone do not establish independent reproduction by another researcher.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
