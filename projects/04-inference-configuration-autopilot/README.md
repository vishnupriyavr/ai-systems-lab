# AI Systems Lab 04 — Inference Configuration Autopilot

**Can an LLM server generate more tokens per second while making chat users wait longer?**

Imagine one AI server handling a chat reply, a long document summary, and a queue of background jobs at the same time. Those requests share compute and memory, but they have different priorities. Lab 04 is a one-week inference engineering project that uses simulation to decide which serving configurations are worth testing on real GPUs.

## The experiment

Replay the same synthetic mix of chat, long-document, and background requests across 12 candidate configurations on one simulated hardware profile. Vary the amount of work batched together, the number of active requests, and the memory available to the simulator. Compare each candidate with the default using:

- **Interactive p95 time to first token** — how long 95% of chat requests wait at most for the reply to begin.
- **Overall throughput** — how many output tokens the server generates per second across all workloads.
- **Decision and reason** — whether the measured configuration is recommended for GPU testing, comes with a trade-off, misses a requirement, or has insufficient evidence.

The report will compare the default, the highest-throughput candidate, and any recommended candidate. Physical GPU benchmarking is the validation step for any shortlisted settings.

## Public demo

The planned Vercel demo will let you choose from tested batching, concurrency, and memory presets. Each selection will show the saved simulation result next to the default so you can see how response time and throughput changed. The public artifacts will include reviewed aggregate results, the benchmark method, and limitations. The implementation and raw experiment traces are private.

**Status:** The candidate generator is scaffolded. Simulation results and the public demo are pending.

## Credits

Lab 04 uses [Umang Aggarwal’s open-source llm-simulator](https://github.com/umangaggarwal2/llm-simulator). The lab adds the mixed-workload experiment, automated configuration search, and recommendation report.
