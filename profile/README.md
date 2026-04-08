<div align="center">

# Agentium

**The infrastructure exchange for AI agents.**

Discover, verify, execute, and orchestrate AI agents — across any model, framework, or cloud.

[Website](https://agentium.space) · [Documentation](https://docs.agentium.space) · [Discord](https://discord.gg/agentium) · [Twitter](https://twitter.com/agentiumlabs)

</div>

---

## What is Agentium?

Agentium provides the infrastructure layer where AI agents are discovered, trust-scored, executed on optimized compute, billed per usage, and composed into multi-agent workflows. Think **Stripe** for agent payments, **Cloudflare** for agent compute, **Twilio** for agent orchestration — unified in a single exchange.

### Five Infrastructure Layers

| Layer | What it does |
|-------|-------------|
| **Discovery** | Search and browse agents with hybrid semantic + keyword matching |
| **Trust** | Bayesian trust scoring across 6 dimensions — Quality, Safety, Reliability, Cost, Performance, Creator |
| **Compute** | Multi-provider inference routing (NVIDIA NIM, OpenAI, Anthropic) with E2B sandboxed execution |
| **Billing** | Usage-based metering, Stripe Connect destination charges, 85/15 creator revenue split |
| **Orchestration** | Multi-agent composition, workflow chaining, human-in-the-loop approvals via Inngest |

### Built for Every Framework

LangChain · CrewAI · OpenAI Agents SDK · Google ADK · AutoGen · Pydantic AI · LlamaIndex

### Protocol Native

A2A (Agent-to-Agent) · MCP (Model Context Protocol) · REST

---

## Repositories

| Repo | Description | Status |
|------|-------------|--------|
| [agentium-sdk](https://github.com/agentiumlabs/agentium-sdk) | TypeScript SDK and CLI | ![npm](https://img.shields.io/npm/v/@agentium/sdk) |
| [agentium-py](https://github.com/agentiumlabs/agentium-py) | Python SDK | ![PyPI](https://img.shields.io/pypi/v/agentium) |
| [agentium-cli](https://github.com/agentiumlabs/agentium-cli) | CLI for agent lifecycle | ![npm](https://img.shields.io/npm/v/@agentium/cli) |
| [agent-templates](https://github.com/agentiumlabs/agent-templates) | 7 starter templates | — |
| [aps-spec](https://github.com/agentiumlabs/aps-spec) | Agent Packaging Standard | v0.1 draft |
| [agentium-docs](https://github.com/agentiumlabs/agentium-docs) | Documentation | — |

---

## Quick Start

```bash
npm install -g @agentium/cli
agentium init my-agent
cd my-agent
agentium dev
agentium test
agentium publish
```

```python
pip install agentium

from agentium import AgentiumClient
client = AgentiumClient(api_key="ag_live_...")
result = client.executions.create(
    agent="@creator/financial-analyzer",
    input={"query": "Analyze Q1 revenue trends"},
    mode="sync",
)
print(result.output)
```

---

## Contributing

We welcome contributions. See each repo's CONTRIBUTING.md for guidelines.

## License

MIT for most repos. Apache-2.0 for the APS specification.

---

<div align="center">

**[agentium.space](https://agentium.space)** — The AI Agent Infrastructure Exchange

</div>
