# Equal scores, different errors: comparing UAV perception models

[中文](paired-evaluation.md) · [TianYan overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyan/)

A shared scene does not guarantee identical observations. To isolate model differences, hold imagery and annotations fixed. If perception also changes subsequent viewpoints, add a [closed-loop experiment](feedback.en.md). [XuFei TianYan](https://www.xufeiai.com/en/tianyan/) supports organizing controlled comparisons.

| Evidence | Supports | Does not establish |
| --- | --- | --- |
| Overall counts | Aggregate detections under one mixture | Which groups improved |
| Group summaries | Offsetting changes by category or condition | Whether both models missed the same object |
| Matched annotations | Joint hits, unique hits and shared misses | Generalization to another distribution |

Align by meaning, not row position. Reordering category summaries must not change an unordered comparison. Names alone are insufficient if the class definition, denominator or counting unit changed.

## What can aggregates prove?

In a thought experiment, both models detect eight of ten labeled objects, counting each object once. At most eight hits coincide. There must be at least six shared hits because sixteen hits are distributed over only ten objects. With eight shared hits, the two misses coincide. With six shared hits there are no shared misses.

For detection counts a and b on the same N objects, the common count lies between **max(0, a + b − N)** and **min(a, b)**. More decimal places cannot resolve the overlap.

When one model leads in one class and trails in another, changing the mixture can reverse the ranking. Report class denominators and choose weights before viewing results. A pooled count alone cannot reconstruct a different mixture.

Recall concerns labeled objects. Precision concerns predictions. Keep empty frames: they can contribute false positives. Mark undefined ratios rather than silently substituting zero. Neighboring video frames are not independent replications.

Compare two kinds of [TianYan evidence](../evidence/README.en.md): a report-order check uses constructed summaries, while actual inference pairs original and degraded images for one fixed model. Only the latter identifies individual changes here. Neither is a head-to-head model benchmark. See [transfer and paired differences](transfer.en.md).

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
