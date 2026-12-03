<div align="center">

🇺🇸 **English** &nbsp;|&nbsp; 🇧🇷 [Português](README.pt-BR.md)

![Bruno Vicco - AI Engineering](https://raw.githubusercontent.com/brunovicco/brunovicco/main/assets/social/github-profile-cover.png)

# Bruno Vicco

### AI solutions engineering and architecture

📍 Taubaté, São Paulo, Brazil &nbsp;|&nbsp; 🌍 Open to international opportunities and relocation

[![Technical articles](https://img.shields.io/badge/Technical_articles-EN_%2F_PT--BR-2465DB?style=flat&logo=readthedocs&logoColor=white)](https://brunovicco.github.io/technical-articles/)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-brunovicco-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/brunovicco)
[![Email](https://img.shields.io/badge/Email-bfvicco%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:bfvicco@gmail.com)

<br />

<a href="https://www.credly.com/badges/3d9d178d-c69f-48ab-98f8-34e948356d21/public_url">
  <img
    src="assets/social/aws-certified-generative-ai-developer-professional.png"
    alt="AWS Certified Generative AI Developer – Professional"
    width="130"
    height="130"
  />
</a>

</div>

I’m an Associate Manager in AI Engineering at Avanade. My 22 years in financial services span team leadership, corporate banking and building AI assistants. On a Banco do Brasil project, I worked with business teams to understand which questions a Teams assistant needed to answer and how to respect each user's existing data permissions.

At Itaú, I reduced an investment assistant’s average context from about **70,000 to 3,000 tokens** by retrieving information only when a query needed it. In a separate financial-services role, I led an enterprise rollout of Claude Code and Claude Enterprise for roughly **250 developers and 150 business users**.

## Selected projects

| Project | Engineering question | Where to start |
| --- | --- | --- |
| [ARCHITECT](https://github.com/brunovicco/architect-ai-framework) | Which parts of an investment assistant need a model? Change a requirement and inspect how the recommendation shifts between deterministic code, retrieval, a workflow and agents. | [Architecture decision method](https://github.com/brunovicco/architect-ai-framework/blob/main/docs/FRAMEWORK.md) |
| [Agent Context Bench](https://github.com/brunovicco/agent-context-bench) | When does delegation pay off? In the original synthetic replay, running the smaller model on its own cost an estimated 91.1% less on OpenAI and 85.3% less on Anthropic than delegating to that same model. Both approaches passed all checks in three repetitions per provider. | [Results by strategy (CSV)](https://github.com/brunovicco/agent-context-bench/blob/main/benchmarks/controls-validation.csv) |
| [Governed LLM Gateway](https://github.com/brunovicco/governed-llm-gateway) | How can an operator explain a model choice? A recorded request shows which model group policy authorized, which deployment served it, how many attempts it took and the trace ID. | [Recorded request](https://github.com/brunovicco/governed-llm-gateway#one-real-governed-request) |
| [Verifiable AI Governance](https://github.com/brunovicco/verifiable-ai-governance) | How does an approval constrain execution? A synthetic walkthrough follows a request from policy and independent approval to signed authorization, runtime checks and a record of the outcome. | [Five-minute walkthrough](https://github.com/brunovicco/verifiable-ai-governance/blob/main/docs/demo/FIVE_MINUTE_WALKTHROUGH.md) |
| [RAGForge](https://github.com/brunovicco/ragforge) | Which retrieval strategy supports an answer about Brazilian financial regulation? The published run compares ten configurations on 60 questions. RAPTOR led on Recall@5, while summary-augmented chunking had the highest citation accuracy in that sample. | [Benchmark scorecard](https://github.com/brunovicco/ragforge/blob/main/docs/BENCHMARK-RESULTS.md) |
| [a2a-otel-kit](https://github.com/brunovicco/a2a-otel-kit) | How do you trace a request across agents and tools? The end-to-end example follows one OpenTelemetry trace across three services using A2A and MCP and checks that a private value stays out of exported spans. | [End-to-end example](https://github.com/brunovicco/a2a-otel-kit/blob/main/examples/end_to_end/README.md) |

## More projects by topic

- **Agent execution and recovery** — Workflow ownership across frameworks, restart and replay, and the overhead of crossing a process or protocol boundary. [Agent Runtime Boundaries Lab](https://github.com/brunovicco/agent-runtime-boundaries-lab) · [StateOps](https://github.com/brunovicco/stateops) · [Agent Boundary Bench](https://github.com/brunovicco/agent-boundary-bench).
- **Data and tool access** — Policy enforcement for a synthetic financial request, an experimental Open Finance Brasil server and OAuth/OIDC for remote MCP tools. [RegulaAI](https://github.com/brunovicco/regulated-ai-control-plane) · [Open Finance BR MCP](https://github.com/brunovicco/openfinance-br-mcp) · [MCP Server Auth Template](https://github.com/brunovicco/mcp-server-auth-template).
- **Customer-facing workflows** — A Salesforce Developer Edition after-sales demo and a payments support challenge with retrieval, customer-scoped tools and human escalation. [Aurora Agentforce](https://github.com/brunovicco/aurora-agentforce) · [Getnet Multi-Agent Support](https://github.com/brunovicco/getnet-multi-agent-support-v2).
- **AI-assisted software delivery** — Evidence for reviewing a proposed change and reusable engineering checks for Python repositories. [Intent to Merge Governance](https://github.com/brunovicco/intent-to-merge-governance) · [Claude Code harness](https://github.com/brunovicco/claude-python-engineering-harness) · [Codex harness](https://github.com/brunovicco/codex-python-engineering-harness).

[Portfolio architecture map](./PORTFOLIO_ARCHITECTURE.md) · [Technical articles in English and Portuguese](https://brunovicco.github.io/technical-articles/)

<details>
<summary><strong>Certifications</strong></summary>

<br>

- [AWS Certified Generative AI Developer – Professional](https://www.credly.com/badges/3d9d178d-c69f-48ab-98f8-34e948356d21/public_url)
- AWS Certified AI Practitioner
- AWS Certified Cloud Practitioner
- Microsoft Certified: Azure Fundamentals
- CPA-20 ANBIMA

</details>
