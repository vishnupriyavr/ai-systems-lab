# Week 4 Local Load and Failure Evidence

## Bounded concurrency

| Concurrent sessions | Completed / attempted | First-audio p95 |
| --- | ---: | ---: |
| 1 | 3/3 | 2.10 s |
| 2 | 6/6 | 20.97 s |
| 5 | 15/15 | 24.40 s |

All attempted sessions completed, but tail latency degraded more than tenfold above one session. The highest locally sustainable tested concurrency was **one**, not five. Small counts make these p95 values effectively tail observations. Every session reused one recording. Swap increased during this load test; success did not imply acceptable latency or resource headroom.

## Stability and overload

A separate 30-turn sequential run completed 30/30 turns, first-audio p50 1478 ms and p95 1751 ms. No swap growth or recorded thermal warning occurred in that run; it does not erase the earlier load-test swap increase. Repeating one clean VPN input measures bounded consistency, not diverse-speaker endurance or long thermal stability.

A six-request admission test completed three requests and explicitly rejected three. Peak active work stayed at the local limit; maximum queue wait was 3.53 s. This protected the machine while still exposing an unacceptable conversational wait. Prefetch item, cost and time enforcement passed separate policy-level tests with an in-memory loader. Exact policy settings remain private.

## Failure and interruption

Six bounded cases exercised Redis connection refusal/timeout, invalid graph path, predictor timeout, authorization revocation and stale source data. Defined fallback, trace completeness and no unauthorized context use were reported for each case. Healthy Redis and graph recovery checks passed. Separate unreachable/hanging endpoints tested client failures without disrupting the working Redis service.

Two timed recorded-audio interruptions cancelled old workers within 1.9 and 3.9 ms, suppressed old audio/evidence and completed replacement topics. No stale result was used and no forced kill was needed. Human speech overlapping live playback was not tested.

These results support local failure handling. They do not establish production chaos resilience, distributed consistency or capacity for different hardware and workloads.
