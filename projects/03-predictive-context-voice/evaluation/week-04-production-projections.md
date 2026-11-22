# Week 4 Production Projection Boundaries

The measured graph is local LadybugDB. Neo4j and NebulaGraph are proposed production targets with planning models, not measured deployments.

## Cost model structure

Managed graph planning multiplies provisioned capacity by a captured unit-hour rate and assumed monthly hours. Self-hosted planning multiplies node count by a captured node-hour rate and adds required storage, network, backup and operating costs where known. Per-session cost divides the included monthly cost by an assumed session volume.

The private study uses conservative, expected and optimistic scenarios. These are historical planning assumptions, not current price quotes, validated bills or a guarantee that the assumed session volume can be served. NebulaGraph compute-only figures omit material storage and operating costs and must be treated as cost floors.

## Performance remains unvalidated

Published benchmarks with different queries, graphs, hardware and concurrency cannot establish this workload's latency or throughput. Local embedded-graph timing cannot be converted directly into a distributed Neo4j/NebulaGraph result. No validated production sessions-per-second or cost-per-successful-session claim follows.

The next evidence is a matched target deployment with the same query workload, authorization constraints, data scale, failure policy and concurrent sessions, plus measured resource use and complete economics. Until then, the release economics gate remains WARN and canary remains blocked.
