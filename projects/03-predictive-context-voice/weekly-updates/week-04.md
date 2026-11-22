# Week 4 Local Voice Validation and Release Decision

The four-week study ends **conditionally locally validated**, with a release warning that blocks canary. Real local components produced a measurable context-path improvement under controlled conditions; target production performance remains unvalidated.

## Delivered

- A modular local stack on an Apple M3 Pro with 18 GB unified memory: Silero VAD, quantized whisper.cpp, the Week 3 predictor, BGE-small ONNX retrieval, Redis, LadybugDB, grounded response templates and Piper speech synthesis.
- A recorded environment and model identities, one live-microphone connectivity test and 500 paired benchmark repetitions using clean recorded fixtures.
- Local quality checks, bounded concurrency, six failure cases, two recorded-audio interruption cases, a 30-turn sequential stability run and overload protection.
- A human review of five generated responses, release gates, blocked canary eligibility and a rollback decision retaining reactive retrieval.
- Shared Release Lab replay compatibility for 500 frozen voice cases and 50 existing SOC baseline cases.

## Main results

The paired first-audio paths had p95 956.5 ms reactive and 867.2 ms predictive. Mean paired improvement was 138.9 ms. The benchmark combines real measured component durations, shares speech-processing stages within each pair, and prepares context using a supplied transcript prefix before the measured path. It does not measure naturally arriving live partial transcripts.

Useful prefetch was 80%; the account-lockout scenario required fallback on every repetition. Expected scenario/state checks passed after fallback. Correct next-state prediction therefore did not imply useful context retrieval.

The local load test completed all attempted sessions, but tail latency rose more than tenfold above one concurrent session. The highest locally sustainable tested concurrency was one. Six bounded failures and two interruption cases passed their local checks; 30 repeated sequential turns completed without failure or swap growth.

## Release decision

Runtime, local safety, quality, controlled latency, reliability and evidence gates passed. Economics remained **WARN** because production costs are projections and target infrastructure is untested. Shadow observations did not consume predictive context; canary was blocked, promotion was not attempted, and rollback selected reactive retrieval.

Human review closed the earlier voice-quality blocker: one reviewer rated five samples 5/5. That is a limited local assessment, not a population-level naturalness result.

The next work is matched production trials and broader live voice evaluation. See the [benchmark](../evaluation/week-04-results.md), [reliability evidence](../evaluation/week-04-reliability.md) and [release decision](../evaluation/week-04-release.md).
