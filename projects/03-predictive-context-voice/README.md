# Predictive Context Voice Runtime Lab

Can a voice assistant prepare the context it will need next before the user finishes speaking, while preserving authorization, grounding and a safe reactive fallback?

Week 1 established the reactive baseline and instrumentation needed to test that question. The local baseline closed on **22 October 2026**. Week 2 added predictive context components; Week 3 compared predictors and kept the learned candidate in shadow mode. Week 4 exercised real local voice components and release controls. The four-week verdict is **conditionally locally validated**, with overall release gate **WARN** and **canary blocked**.

## Reference workload

Five bounded enterprise IT-support scenarios cover VPN/login failure, account lockout, device compliance, service outage and software-access requests. Each has permitted roles, required context, a state sequence and an expected outcome. These are workload contracts, not evidence that the assistant can autonomously complete those operations.

## Week 1 result

- Versioned workload and provider-neutral runtime boundaries.
- A secondary corpus of 500 adapted, weakly labelled support tickets.
- Five clean and five noisy synthetic speech fixtures.
- Local reactive retrieval, graph progression, cache reuse, grounded response preparation, cancellation, correlated timing and provenance.
- A 10-case hashed workload export validated against the existing Release Engineering Lab contract.

The 10 narrow audio fixtures achieved 10/10 retrieval matches. The separate ticket smoke test achieved 48% agreement with weak labels. Neither result measures next-state prediction or production task completion. Fixture-runtime p50/p95 was 2.7529/3.0295 ms, excluding live speech recognition and generated speech. See [results and measurement limits](evaluation/week-01-results.md).

## Week 2 result

Week 2 added 50 owner-reviewed synthetic conversations, rules and transition-frequency predictors, asynchronous authorized prefetch, and a scoped one-use cache with consumption-time checks. Review was owner glance approval, not an independent detailed audit.

A paired replay over 200 turns reported 100% next-state top-k recall and 100% modelled context usefulness, with mean latency changing from 37.4 to 10.45 ms under a deterministic cost model. These are source-linked pipeline checks: the graph and benchmark share a source, and the replay models reuse rather than executing the full prefetch/cache lifecycle. They do not establish independent prediction quality or measured voice speedup. See [Week 2 results](evaluation/week-02-results.md).

## Week 3 result

Rules, transition-frequency lookup and transcript-only logistic regression each matched 40/40 synthetic challenge turns. Under simulated ASR revisions, the learned predictor fell to 28/40 (70%), including four high-confidence errors. Rules and graph lookup retained correct structured scenario/state inputs, so their text-perturbation stability is not an equal-input generalization win.

**Decision: adjust; continue logistic regression in shadow mode**, with rules, then Markov when available, then reactive retrieval as the documented fallback chain. Jev remains `INSUFFICIENT_EVIDENCE`: no live outputs were collected. Local candidate packages preserve evidence, but do not authorize promotion. See [Week 3 evaluation](evaluation/week-03-results.md).

## Week 4 result

The controlled M3 Pro study used Silero, whisper.cpp, BGE-small ONNX, Redis, LadybugDB, grounded templates and Piper. Across 500 paired repetitions of five clean recordings, first-audio path p95 was 956.5 ms reactive versus 867.2 ms predictive, with a mean paired improvement of 138.9 ms. These paths are assembled from measured component durations with shared VAD/ASR/TTS stages and a supplied transcript prefix for prefetch; they are not two independently timed live conversations.

Useful prefetch was 80%, with 20% fallback; all account-lockout repetitions required fallback. Controlled output checks passed after fallback. One locally sustainable active session, bounded failure/interruption tests, a 30-turn stability test and a single-reviewer five-sample voice assessment define the local scope. Production performance remains unvalidated. See [Week 4 results](evaluation/week-04-results.md).

## Week 4 public artifacts

- [Week 4 engineering update](weekly-updates/week-04.md)
- [Real local runtime architecture](architecture/week-04-local-runtime.md)
- [Controlled voice benchmark card](datasets/week-04-controlled-voice.md)
- [Paired results and quality](evaluation/week-04-results.md)
- [Load, failures and interruption](evaluation/week-04-reliability.md)
- [Release gates and shared replay](evaluation/week-04-release.md)
- [Production projection boundaries](evaluation/week-04-production-projections.md)
- [Conditional local validation decision](decisions/0006-conditional-local-validation.md)
- [Week 4 safety evidence](threat-model/week-04-local-validation.md)
- [Week 4 social-post draft](communications/week-04-linkedin.md)

## Week 3 public artifacts

- [Week 3 engineering update](weekly-updates/week-03.md)
- [Predictor comparison architecture](architecture/week-03-predictor-comparison.md)
- [Learned predictor and evaluation data card](datasets/learned-predictor-v0.1.md)
- [Week 3 matched comparison](evaluation/week-03-results.md)
- [Calibration, robustness and graph ablation](evaluation/week-03-robustness.md)
- [Keep the learned predictor in shadow mode](decisions/0005-keep-learned-predictor-in-shadow.md)
- [Week 3 safety evidence and gaps](threat-model/week-03-model-risk.md)
- [Week 3 social-post draft](communications/week-03-linkedin.md)

## Week 2 public artifacts

- [Week 2 engineering update](weekly-updates/week-02.md)
- [Predictive context architecture](architecture/week-02-predictive-context.md)
- [Multi-turn benchmark card](datasets/multiturn-v0.2.md)
- [Week 2 evaluation](evaluation/week-02-results.md)
- [Revalidate context before consumption](decisions/0003-revalidate-context-before-consumption.md)
- [Keep modelled comparison separate from release approval](decisions/0004-modelled-comparison-is-not-release-approval.md)
- [Week 2 safety evidence and gaps](threat-model/week-02-context-lifecycle.md)
- [Week 2 social-post draft](communications/week-02-linkedin.md)

## Week 1 public artifacts

- [Week 1 engineering update](weekly-updates/week-01.md)
- [Reactive baseline architecture](architecture/week-01-reactive-baseline.md)
- [Workload and dataset strategy](datasets/workload-v0.1.md)
- [Week 1 evaluation](evaluation/week-01-results.md)
- [Deterministic baseline decision](decisions/0001-freeze-local-reactive-baseline.md)
- [Separate benchmark roles decision](decisions/0002-separate-stress-tests-from-prediction.md)
- [Safety boundaries and limitations](threat-model/public-summary.md)
- [Week 1 social-post draft](communications/week-01-linkedin.md)

## Next experiment

The next experiments are diverse-speaker live voice tests with streaming partial transcripts, human interruption during playback, longer thermal tests, blinded multi-rater voice assessment and matched target-database deployments. Jev still needs matched live evidence. Local measurements and shared replay compatibility do not establish production capacity or justify activating predictive consumption.

This public package contains engineering summaries and aggregate evidence. Complete fixtures, traces, labels, prompts, implementation and operational policy internals remain private under the repository's [disclosure policy](../../DISCLOSURE.md).
