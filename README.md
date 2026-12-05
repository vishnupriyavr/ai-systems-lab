# AI Systems Lab

Public engineering notes for production AI systems in high-stakes workflows.

This repository publishes architecture, decision records, evaluation methods, and sanitized examples. Implementations, complete evaluation sets, prompts, routing heuristics, traces, credentials, and security-control internals remain private.

## Projects

| Project | Question | Status |
| --- | --- | --- |
| [MCP-Based SOC Copilot](projects/01-mcp-soc-copilot/README.md) | How should rules, small language models, retrieval, and human authority divide SOC triage work? | Four-week sprint complete |
| [LLM Release Engineering Lab](projects/02-llm-release-engineering/README.md) | What evidence and controls should an AI change satisfy before progressive delivery? | Two week sprint complete |
| [Predictive Context Voice Runtime Lab](projects/03-predictive-context-voice/README.md) | Can preparing authorized context early reduce voice response latency? | Four-week local study complete; conditionally validated, canary blocked |
| [Inference Configuration Autopilot](projects/04-inference-configuration-autopilot/README.md) | Which LLM serving configurations are worth benchmarking on GPUs? | One-week sprint scaffolded |

## Disclosure boundary

The material here is designed to explain what was built, why decisions were made, and how claims are evaluated without reproducing a deployable security product. See [DISCLOSURE.md](DISCLOSURE.md).

## License

Documentation and sanitized examples are licensed under the [MIT License](LICENSE). Third-party datasets and specifications retain their original licenses and terms.
