# Engineering Portfolio

![Project banner](docs/portfolio-banner.svg)

**Independent engineering projects and technical writing by Himanshu Adhwaryu on applied AI, distributed systems, and data platforms.**

[Project index](#project-index) · [Engineering focus](#engineering-focus) · [Publication principles](#publication-principles) · [![Secret history scan](https://github.com/hadhwaryu/engineering-portfolio/actions/workflows/secret-scan.yml/badge.svg)](https://github.com/hadhwaryu/engineering-portfolio/actions/workflows/secret-scan.yml)

## Project index

| Project | What you can explore |
| --- | --- |
| [StreamOps AI](https://github.com/hadhwaryu/streamops-ai) | Reproduce a Kafka consumer slowdown and recovery. Follow the [demo](https://github.com/hadhwaryu/streamops-ai/blob/main/docs/demo.md), trace the [architecture](https://github.com/hadhwaryu/streamops-ai#architecture), and inspect the [measured results](https://github.com/hadhwaryu/streamops-ai#measured-results). |

The StreamOps AI demo uses a fictional Kafka workload.

Each published project should include a problem statement, architecture, reproducible setup, testing and verification instructions, and documented limitations.

## System at a glance

```mermaid
flowchart LR
 A["Engineering question"] --> B["Reference implementation"]
 B --> C["Verification"]
 C --> D["Architecture write-up"]

    classDef input fill:#dbeafe,stroke:#2563eb,color:#172554
    class A input
    classDef process fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    class B,C process
    classDef result fill:#f3e8ff,stroke:#7e22ce,color:#3b0764
    class D result
```

## Engineering focus

| Area | Topics |
| --- | --- |
| Applied AI | Structured outputs, tool calling, retrieval, evaluations, and human oversight |
| Distributed systems | Durable execution, idempotency, retries, failure recovery, and observability |
| Data platforms | Event-driven architecture, streaming, integration patterns, and cloud design |
| Developer productivity | Agent-assisted engineering, repeatable workflows, and quality gates |

## About me

I work at the intersection of enterprise architecture, distributed data systems and applied AI. My focus is translating complex technical requirements into reliable, explainable systems, with clear operational boundaries and practical demonstrations.

## Publication principles

- Independent reference implementations and synthetic or appropriately licensed data.
- Clear separation between demonstrated behavior and proposed production improvements.
- No employer or customer confidential material, credentials, or private interview notes.
- Reproducible examples with explicit security and operational boundaries.

Explore my public repositories on [GitHub](https://github.com/hadhwaryu).
