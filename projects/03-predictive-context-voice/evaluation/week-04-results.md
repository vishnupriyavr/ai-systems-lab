# Week 4 Paired Local Results and Quality

## Verdict and method

The frozen local study supports **conditional local validation**, not production activation. It includes 100 reactive/predictive pairs per scenario after five warm-ups: 500 repetitions of five clean recordings on the recorded M3 Pro stack.

Each path's first-audio value is assembled from measured VAD, ASR, context and first-PCM synthesis durations. VAD/ASR/TTS measurements are shared within a pair; context paths are measured separately. Prefetch finishes before the measured speech-end path using a supplied first-half transcript. These are component-derived paired measurements, not two independent live end-to-end trials or a demonstration of real early-ASR scheduling.

## First-audio paths

| Mode | p50 | p95 | p99 | Maximum |
| --- | ---: | ---: | ---: | ---: |
| Reactive | 886.6 ms | 956.5 ms | 1004.7 ms | 1650.9 ms |
| Predictive | 730.4 ms | 867.2 ms | 922.7 ms | 1403.2 ms |

Mean paired predictive-minus-reactive delta was **-138.9 ms**; median delta was -167.2 ms. Aggregate p95 decreased by 9.3%. Aggregate percentile differences and the mean of paired differences describe different statistics.

## Utility and output checks

| Measure | Result |
| --- | ---: |
| Useful prefetch | 80% |
| Wasted prefetch | 20% |
| Reactive fallback | 20% |
| Partial-text next-state top-1 accuracy | 100% |
| Reactive scenario/state correctness | 100% |
| Predictive scenario/state correctness after fallback | 100% |
| Clean benchmark mean ASR WER | 0% |

Account lockout had no useful scenario prefetch in its 100 repetitions and always fell back. The state predictor was correct while partial-text scenario retrieval selected the wrong context. Correct state prediction and useful retrieval are separate requirements.

Usefulness is determined against the known expected fixture scenario. It does not validate a live detector of incorrect cached context. Correctness here means expected scenario/state agreement, not successful account recovery or other completed support operations. One shared response synthesis per pair also cannot establish independent output-quality equivalence between two live systems.

## Component durations

| Component | p50 | p95 |
| --- | ---: | ---: |
| VAD | 48.5 ms | 55.5 ms |
| ASR | 517.7 ms | 566.3 ms |
| Prefetch outside measured response path | 152.7 ms | 170.7 ms |
| Reactive context | 168.6 ms | 187.2 ms |
| Predictive context | 0.2 ms | 164.1 ms |
| TTS first PCM | 135.7 ms | 185.2 ms |

Predictive context p95 includes reactive fallback. Component percentiles cannot be added to reconstruct aggregate percentiles. Piper emits sentence-level chunks; first PCM availability is close to sentence synthesis completion, rather than proof of low-latency playback or within-sentence streaming.

## Separate quality evaluation

On ten controlled speech samples plus ten synthetic negative samples, VAD precision/recall/F1 was 100%. Five clean/five noisy ASR recordings produced mean WER 0%/2%; retrieval recall@1/@3 was 100% with MRR 1.0. The predictor matched all ten ASR-derived cases but recorded ECE 0.313 and Brier 0.174, reinforcing the need for confidence caution. These ten cases do not overturn Week 3's revision failures.

Piper's automated round-trip WER was 1.7%. The completed human review rated all five responses 5/5, mean 5.0, from one reviewer. This supersedes the earlier quality report's pending MOS field. It is not a blinded multi-rater naturalness study.

## Evidence scope

These historical numbers come from the frozen real-component benchmark summary/components, quality evaluation, completed human review and release decision. The runner's path construction was inspected. A later 150-pair persistent-ASR/tiny-model result is a separate experiment; its scores are not merged into this release's 500-pair evidence. No benchmark was rerun to author these artifacts.
