# Week 4 Controlled Voice Benchmark

## Design

Five bounded IT-support scenarios each contribute one clean recording, repeated 100 measured times after five warm-ups per scenario: **500 paired repetitions**, not 500 independent conversations. The scenarios remain VPN/login failure, account lockout, device compliance, service outage and software access.

The benchmark executes real local voice, retrieval, cache, graph and synthesis components. A deterministic first half of the expected transcript supplies the early-context input; this is not a live partial-ASR event. Common VAD, ASR and TTS durations are shared within each pair so the comparison isolates the context path.

## Separate quality samples

ASR and retrieval quality use five clean and five noisy recordings. VAD adds ten synthetic silence/noise negatives to ten speech samples. Piper quality includes five generated responses with automated round-trip transcription and one human reviewer. The 30-turn stability run and load/admission tests reuse one clean VPN recording.

## Appropriate interpretation

Repeated runs expose local timing variation, integration behavior and narrow correctness failures. They do not expand speaker, linguistic or task diversity. Perfect recognition or retrieval scores on this small fixture set cannot establish generalization.

This voice benchmark differs from the earlier 50-conversation text benchmark and the secondary 500-ticket corpus. Those data counts must not be substituted for its five unique clean recordings. Raw recordings, full expected labels and detailed traces remain private.
