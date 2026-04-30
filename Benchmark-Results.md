2026/04/30

**KieBase build**
```
Benchmark                                          (ruleCount)  (ruleType)  (runConfig)  Mode  Cnt   Score   Error  Units
KieBaseBuildUsingPreBuildArtifactsBenchmark.build          100   multiJoin         none  avgt    3  16.060 ± 4.225  ms/op
KieBaseBuildUsingPreBuildArtifactsBenchmark.build          100   multiJoin      ruleast  avgt    3   4.292 ± 1.389  ms/op
KieBaseBuildUsingPreBuildArtifactsBenchmark.build          100   multiJoin   exec-model  avgt    3   8.256 ± 0.916  ms/op
```

```
Benchmark                                                    (ruleCount)  (ruleType)  Mode  Cnt    Score    Error  Units
KieBaseBuildNoPersistenceBenchmark.buildWithDrlxNoPersist            100   multiJoin  avgt    3  698.412 ± 96.947  ms/op
KieBaseBuildNoPersistenceBenchmark.buildWithExecutableModel          100   multiJoin  avgt    3   91.091 ±  9.938  ms/op
```

```
Benchmark                                                        (ruleCount)  (ruleType)  Mode  Cnt    Score     Error  Units
KieBasePreBuildPersistenceBenchmark.preBuildWithDrlx                     100   multiJoin  avgt    3  710.257 ± 236.990  ms/op
KieBasePreBuildPersistenceBenchmark.preBuildWithExecutableModel          100   multiJoin  avgt    3   89.975 ±   9.152  ms/op
```

Note: I have been focusing on `KieBaseBuildUsingPreBuildArtifactsBenchmark` = KieBase build time after prebuild. We will be able to look at the "preBuild" performance later.

---

**KieSession execution**
```
Benchmark                                                (ruleCount)  (ruleType)  Mode  Cnt   Score   Error  Units
KieSessionFireAllRulesBenchmark.fireWithDrlx                     100       alpha  avgt    5  13.907 ± 0.379  us/op
KieSessionFireAllRulesBenchmark.fireWithDrlx                     100  multiAlpha  avgt    5   2.533 ± 0.085  us/op
KieSessionFireAllRulesBenchmark.fireWithDrlx                     100        join  avgt    5  44.210 ± 4.890  us/op
KieSessionFireAllRulesBenchmark.fireWithDrlx                     100   multiJoin  avgt    5  67.300 ± 1.356  us/op
KieSessionFireAllRulesBenchmark.fireWithExecutableModel          100       alpha  avgt    5  11.150 ± 0.269  us/op
KieSessionFireAllRulesBenchmark.fireWithExecutableModel          100  multiAlpha  avgt    5   1.102 ± 0.006  us/op
KieSessionFireAllRulesBenchmark.fireWithExecutableModel          100        join  avgt    5  31.037 ± 0.301  us/op
KieSessionFireAllRulesBenchmark.fireWithExecutableModel          100   multiJoin  avgt    5  42.001 ± 0.475  us/op
```
I expected that there is almost no difference in execution, but exec-model is slightly faster. It's worth digging deeper.