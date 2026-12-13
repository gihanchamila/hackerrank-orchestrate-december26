# Architecture

## System context and data flow

```mermaid
flowchart LR
    User[Participant] --> CLI[Local Python command]
    Data[(Immutable release)] --> Read[Scoped evidence tools]
    CLI --> Agent[Campaign service]
    Agent --> Read
    Agent --> Adapter[Model adapter]
    Adapter -. Approved inputs only .-> Provider[Qualified runtime model]
    Agent --> Run[Run directory]
    Run --> Check[Independent evaluator]
    Data --> Check
    Check --> Reports[Verdicts and usage report]
    Run --> Writer[Ordered CSV writer]
    Writer --> Check
    Writer --> CSV[Root output.csv]
    User -. Separate approval .-> Portal[HackerRank browser or MCP]
```

The program advises the operator. It cannot place ads, access the participant's HackerRank session or transfer artifacts. The writer produces a candidate locally and publishes it only after checking completeness. The evaluator also reads the exact candidate bytes.

## Components and dependency direction

```mermaid
flowchart TD
    Entry[main.py] --> Service[Single case service]
    Entry --> Runner[Run coordinator]
    Runner --> Service
    Service --> Repo[Evidence repository]
    Service --> Media[Media reader]
    Service --> Model[Structured model port]
    Service --> Metrics[Metric functions]
    Service --> Terms[Booking strategies]
    Service --> Tests[Comparison analysis]
    Repo --> Types[Immutable domain values]
    Metrics --> Types
    Tests --> Types
    Terms --> Types
    Audit[Evaluation entry point] --> Schema[Wire contracts]
    Audit --> Raw[Separate source queries and checks]
    Service --> Schema
```

- Construct concrete readers, clock, model adapter and trace writer at the CLI boundary. Pass narrow arguments to functions. Use a small protocol for external calls so tests can inject deterministic doubles. Keep pure functions independent of files, models and global singletons.
- Use a repository for scoped SQL, a staged pipeline for orchestration, and strategy functions for genuinely different objectives and booking rules. A mapping from supported objective to function suffices. A factory hierarchy, service locator and DI container add no required behavior.
- One process owns output order and checkpoints. Start serially. If measured I/O warrants concurrency, use a bounded worker pool, one connection per worker, a shared provider quota and a single ordered writer. Check parallel results against a fixed serial replay.
- Evaluation shares serialization types and source identifiers. It owns selection queries and arithmetic checks. It must be able to disagree with the generator.
- A future online service would need user identity, tenant separation, quotas and external durability. Do not add these to the finite local batch.
