# Azure AI Lab

Open research and builds on Microsoft Foundry, Azure OpenAI and Microsoft Agent Framework. Focus: realtime voice agents, agent evaluation and agentic commerce.

Every project here tests a claim. If the data says the claim is wrong, that gets published too.

## Projects

| # | Project | Question it answers | Status |
|---|---|---|---|
| 001 | [Foundry voice-agent evals](specs/001-foundry-voice-evals/spec.md) | Can Foundry's built-in evaluators be gamed, and do their scores match human judgment on voice-agent calls? | Spec |
| 002 | [Azure Realtime voice MCP server](specs/002-realtime-voice-mcp/spec.md) | Can any MCP client hold a natural voice conversation through Azure OpenAI Realtime, and what latency does MCP add? | Spec |
| 003 | [Agentic commerce on Agent Framework](specs/003-maf-agentic-commerce/spec.md) | How much of the UCP conformance suite do LLM-driven buyer and seller agents pass, and where do they break? | Spec |
| 004 | [Indic voice benchmark](specs/004-indic-voice-benchmark/spec.md) | How do Azure Speech and Realtime compare with Sarvam and local models on Hindi, Telugu, Tamil and Indian English? | Spec |

## How each project runs

Specs are written with [Spec Kit](https://github.com/github/spec-kit). Each project lives in `specs/NNN-name/` (spec, research hypotheses, plan, tasks) and its code in `projects/NNN-name/`. Every deployable project stands up with `azd up` and comes down with `azd down`.

Rules for the repo are in [.specify/memory/constitution.md](.specify/memory/constitution.md).

## Related

- [azure-realtime-webrtc](https://www.npmjs.com/package/azure-realtime-webrtc) (npm) and [az-realtime-webrtc](https://pypi.org/project/az-realtime-webrtc/) (PyPI)
- Writing: [komalvardhan.com](https://komalvardhan.com)

## Licence

MIT
