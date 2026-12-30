# From simulation to flight: how should UAV vision generalization be tested?

[中文](transfer.md) · [TianYan overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyan/)

**Repeating predictions on the same images establishes repeatability, not generalization.** Studying distribution shift requires changing input conditions. Claims about field performance require independent field evidence not used for tuning. Research groups can use [XuFei TianYan](https://www.xufeiai.com/en/tianyan/) to connect models, data splits and evaluation results while separating these questions.

## Turn a performance problem into three experiments

| Question | Hold fixed | Change | Comparison unit |
| --- | --- | --- | --- |
| Does degradation affect predictions? | Weights, source samples and labeling rules | An observation condition such as blur | A base image and its variants |
| Does the model generalize to a new site? | Model, metrics and protocol | Previously unseen sites, dates or flights | An independent site or flight |
| Do decisions transfer? | Mission, initial state and range of external variation | The policy and observations that follow from it | A complete closed-loop trial |

The first design preserves scene content to isolate a change. The second requires genuinely different content. Randomly splitting adjacent frames from one flight can turn background familiarity into apparent generalization. Group by site or flight, split the groups, then generate variants. Keep all variants of each image in the same group.

## Count both losses and gains within pairs

For N pairs with valid labels, let L count correct-to-incorrect changes and G count incorrect-to-correct changes. Accuracy after degradation minus original accuracy is **(G − L) / N**. Five changes in each direction leave the aggregate unchanged while ten samples change correctness. In multiclass tasks, a change from one wrong class to another is invisible to this difference. Count class changes separately.

In the [TianYan pattern experiment](../evidence/README.en.md), six samples became incorrect under stronger blur, and none improved. (0 − 6) / 32 is a drop of 18.75 percentage points. Errors concentrated in one orientation rather than spreading evenly. Repeating the same errors in two processes did not double the number of independent base images.

If degradation removes cues needed even by a human, the original label can remain true of the object but no longer be recoverable from the observation. Report the fraction of unreadable samples and their scoring policy separately. Do not selectively remove mistakes after scoring.

## What evidence brings a study closer to sim-to-real?

- **Cover variation.** Define lighting, blur and background ranges on development data. Varying training conditions differs from disturbing inputs at test time. See [domain randomization](https://arxiv.org/abs/1703.06907) and [robustness to common corruptions](https://arxiv.org/abs/1903.12261).
- **Reserve an external comparison.** Freeze the model. For independently collected real data not used for selection, report denominators, false alarms and misses by site. Tuning on these results requires a fresh holdout.
- **Account for dependence.** A thousand frames from one flight are not a thousand flights. To assess variability, resample independent flights or sites, keeping pairs within each group together. If independent groups are scarce, show group differences rather than a misleadingly narrow interval.
- **Include feedback.** If a prediction changes the next viewpoint, an average on fixed images cannot predict mission outcomes. Add a [feedback test](feedback.en.md) to separate model changes from changes in what it sees.

The teaching experiment distinguishes input perturbation from [inference reruns](reproduction.en.md). It does not test transfer to real aerial imagery.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
