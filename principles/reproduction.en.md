# Did the lab reproduce the experiment or just retrieve a result?

[中文](reproduction.md) · [TianYan overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/tianyan/)

An old report can be retrieved twice. Old outputs can be rescored. Neither proves a new algorithm execution. [XuFei TianYan](https://www.xufeiai.com/en/tianyan/) is intended for research teams comparing experiments and handing them to another operator.

| Action | What it checks | Another observation? |
| --- | --- | --- |
| Retrieve a record | Availability | No |
| Recompute a metric from previous predictions | Calculation and scoring | No |
| Start a new execution under fixed conditions | Repeatability | A new run, not necessarily an independent sample |
| Independently reconstruct the study | Sufficiency of the handoff | State the independence of data, environment and random factors separately |

Two requests need not mean two executions. Two distinct reports can also use the same frozen predictions. Specify which stage actually ran again.

## Copy conditions, not conclusions

A plan describes the intended experiment. A run records an execution. An artifact results from that execution. A conclusion interprets the evidence. Copying a plan is useful; treating previous results as new observations is not.

In the [versioned record test](../evidence/README.en.md), retries and new executions produced different counts. After an input revision, a copy retained the revised conditions without prior runs, outputs or conclusions. This checks records only. A separate test loaded the same fitted model in two fresh processes and obtained matching predictions on every input. This is a same-machine inference rerun, not independent training or reproduction by a different group.

## Define success before testing

For deterministic computations, check item-level agreement at a declared precision. For stochastic work, fix metrics, strata, independent units and acceptable variation in advance. For a handoff, a new operator must be able to recover the inputs, runtime assumptions and criteria in an authorized environment. Where only rescoring is possible, report that boundary.

A public abstract can describe variables, units, differences and limitations without distributing private inputs or implementation details.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
