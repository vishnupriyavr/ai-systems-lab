# Week 4 Real Local Runtime

```mermaid
flowchart LR
    A[Recorded audio or microphone smoke input] --> B[Silero VAD]
    B --> C[whisper.cpp transcript]
    C --> D[BGE-small retrieval]
    D --> E[Redis and LadybugDB context]
    E --> F[Grounded response template]
    F --> G[Piper response audio]
    H[Supplied transcript prefix in benchmark] --> I[Shadow predictor and early retrieval]
    I --> J[Prepared context]
    J --> K{Useful context in controlled comparison?}
    K -->|yes| F
    K -->|no| D
    L[Superseding turn] --> M[Cancel old worker and suppress stale output]
```

## Recorded local stack

The release study records an Apple M3 Pro, 18 GB unified memory, macOS arm64 and Python 3.12.5. Speech recognition uses whisper.cpp `small.en-q5_1`; retrieval uses INT8 BGE-small-en-v1.5 ONNX. Redis and embedded LadybugDB replace the originally proposed production storage path. Deterministic templates construct responses; Piper generates audio. No general-purpose response LLM is required by this experiment.

Model identities and hashes are retained privately in the environment manifest. The capture includes a non-clean working tree and a readiness snapshot where Redis was unreachable; successful runtime/recovery evidence is separate from that inventory. The manifest supports component identification, not a claim that a clean source revision alone reproduces every measured condition.

## Experimental and release paths

The paired benchmark completes early retrieval from a known transcript prefix, then measures speech and context components. Useful context is identified by matching the retrieved scenario to the fixture's expected scenario. That label-assisted check is an evaluation convenience, not a deployable correctness detector. Live consumption needs authorization, freshness and usefulness checks that do not consult evaluation labels.

The experiment's predictive comparison is distinct from the rollout state. The recorded rollout keeps prediction in shadow mode and disables predictive context consumption. Worker-based interruption suppresses superseded output in bounded recorded-audio tests.

## Remaining boundaries

The benchmark does not establish live streaming ASR prediction, simultaneous human speech/playback, distributed graph behavior or production throughput. Neo4j and NebulaGraph remain projection targets; LadybugDB timing cannot establish their performance. A later persistent-ASR/tiny-model experiment uses a different configuration and is separate from this frozen release study.
