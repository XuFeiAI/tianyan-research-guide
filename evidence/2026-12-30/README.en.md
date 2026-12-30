# TianYan evidence | Can repeatable inference still be wrong?

[中文](README.md) · [Evidence index](../README.en.md) · [TianYan](../../README.en.md)

**A model can repeat the same mistake.** Two fresh processes in a local XuFei TianYan V0.1B classification experiment agreed on all 128 paired predictions. Under stronger blur, both misclassified the same six horizontal patterns as vertical. Agreement between runs and agreement with reference labels answer different questions.

**Recorded 2026-12-30.** The teaching patterns were synthetic. The predictions came from actual model inference. These counts are neither a platform accuracy rating nor an estimate of performance on aerial imagery.

## Change only the blur, then restore the original input

We fitted a classifier on 128 synthetic patterns solely for this exercise, then held the model fixed. The test set used 32 other patterns: 16 horizontal and 16 vertical. Each retained its sample ID throughout. We generated each blur level from the original image. The final condition reused the original input; it did not attempt to deblur a degraded image.

TianYan's job manager ran the experiment tasks and its classification evaluator executed the model. A and B were fresh processes on the same machine, each starting with an empty working directory, loading the same fitted model and generating the same test inputs. B did not read A's predictions. Each process ran the conditions in this order:

| Input | Correct in A | Correct in B | Horizontal correct per run | Vertical correct per run | Changes vs. original per run |
| --- | ---: | ---: | ---: | ---: | ---: |
| Original | 32/32 | 32/32 | 16/16 | 16/16 | 0 |
| Mild blur | 32/32 | 32/32 | 16/16 | 16/16 | 0 |
| Stronger blur | 26/32 | 26/32 | 10/16 | 16/16 | 6 |
| Original restored | 32/32 | 32/32 | 16/16 | 16/16 | 0 |

![TianYan job log showing the four measured counts from process A on synthetic patterns](runs.png)

Detail from the TianYan workbench. The evaluation task wrote the counts to the job log. Both runs together produced 256 predictions but still used just 32 base images. Repeated observations do not expand the underlying sample.

## Audit the result without installing software

Open the [per-image observations](observations.csv). H means horizontal and V means vertical. Each row represents one base image. The second column is the reference orientation set at generation. The next four column pairs follow the order of the table above, A then B in each pair. The last four columns identify the product, version, date and scope.

1. **Repeatability:** Compare A with B within the same row and condition. All 32 × 4 = 128 pairs match.
2. **Correctness:** Compare the stronger-blur predictions with the label in each row. In both processes the errors were H08, H09, H10, H12, H13 and H14. H08, for example, was labeled H, but both processes predicted V.
3. **Restoration:** Compare the first and last conditions. All six returned to H. The other 26 also matched their original predictions.

Equal totals alone would not establish whether the same images were wrong. Checking agreement alone would overlook all six errors.

## Training and testing are separate

![TianYan training loss history for the synthetic pattern classifier](fitting.png)

The chart records the fitting phase. Declining training loss is not evidence that the model will classify unseen, blurred inputs correctly.

**Scope.** This test covers fresh-process inference on one machine with a fixed model, and changes under two relative levels of blur. It does not test independent retraining, cross-device replication or performance in flight. The blur levels are not camera specifications. The public table supports checking the arithmetic, not reconstructing the model.

[Separate experiment: feedback vs fixed replay](feedback.en.md) · [XuFei TianYan research platform](https://www.xufeiai.com/en/tianyan/)

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, internal evaluation and teaching. No product software or software license is included.
