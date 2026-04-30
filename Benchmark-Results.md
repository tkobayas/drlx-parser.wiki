2026/04/30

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
