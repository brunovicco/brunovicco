[← Profile](./README.md) · [Português](./PORTFOLIO_ARCHITECTURE.pt-BR.md) · **English**

# AI portfolio architecture map

How much autonomy does an assistant need? Who authorizes a model call? What happens when execution stops halfway through a delegation? Each section follows a design decision to the implementation, trace or experiment you can inspect.

[Design](#architecture-choices) · [Models](#model-execution) · [Agents](#agent-recovery) · [Evaluation](#experimental-evaluation) · [Domains](#projects-by-domain)

## Architecture choices

In an **investment assistant**, looking up a position, explaining a product and executing a transaction have different requirements for data, predictability and approval. [ARCHITECT](https://github.com/brunovicco/architect-ai-framework) starts with the business objective and constraints. Its sensitivity analysis shows which changes to those requirements would alter the recommendation. [Decision method and criteria](https://github.com/brunovicco/architect-ai-framework/blob/main/docs/FRAMEWORK.md)

To examine how much control to give the model, [Controlled Autonomy Lab](https://github.com/brunovicco/controlled-autonomy-lab) compares six patterns on incident scenarios, from a single augmented call to an agent that chooses tools.

## Model execution

The application sends the workload, risk level and data classification to the [Governed LLM Gateway](https://github.com/brunovicco/governed-llm-gateway). The [Policy Model Router](https://github.com/brunovicco/policy-model-router) determines the permitted model group. The Gateway selects a deployment within that group and keeps retries and fallback within the authorized scope.

```mermaid
flowchart TD
    G["Gateway receives request"] --> R{"Router authorizes a group?"}
    R -->|No| D["Stop before inference"]
    R -->|Yes| E["Select eligible deployment"]
    E --> P["Call provider"]
    P --> T["Record execution and trace"]
```

In the published request, policy authorized the `balanced` group. The Gateway selected an NVIDIA deployment and completed the call on its first attempt in **1,644 ms**. The console ties the policy decision to the serving model and its trace. Cumulative spend accounting is implemented separately from the current request path. [Recorded request](https://github.com/brunovicco/governed-llm-gateway#one-real-governed-request) · [Spend accounting scope](https://github.com/brunovicco/governed-llm-gateway/blob/main/docs/project/SPEND_ACCOUNTING.md)

**Who can approve execution?** [Verifiable AI Governance](https://github.com/brunovicco/verifiable-ai-governance) follows an independent approval through signed authorization and runtime enforcement. [RegulaAI](https://github.com/brunovicco/regulated-ai-control-plane) demonstrates how policy constrains data, provider and tool access for a synthetic financial operation. Its default demo runs locally. [Approval walkthrough](https://github.com/brunovicco/verifiable-ai-governance/blob/main/docs/demo/FIVE_MINUTE_WALKTHROUGH.md) · [Synthetic financial operation](https://github.com/brunovicco/regulated-ai-control-plane/blob/main/docs/DEMO.md)

## Agent recovery

In the [Agent Runtime Boundaries Lab](https://github.com/brunovicco/agent-runtime-boundaries-lab), LangGraph owns workflow state. An Agno specialist receives a delegation over A2A and calls the Gateway for inference. PostgreSQL holds two records. The **checkpoint** tracks where the workflow can resume. The **effect ledger** stores the delegation key and, once known, its result.

| Delegation state | Recovery behavior |
| --- | --- |
| Result recorded | The orchestrator reuses the stored result for the same key. |
| Attempt recorded, result pending | The remote call may have finished before the crash. A retry can invoke the specialist again. |

**One recorded execution.** With synthetic merchant data, the first call took **6.54 s**. Replaying the same identifiers returned the stored result in **85 ms**. The trace contains two linked spans, one from the LangGraph orchestrator and one from the Agno specialist. [Execution and replay record](https://github.com/brunovicco/agent-runtime-boundaries-lab/blob/main/docs/evidence/otel-live-run.json) · [Pending-reservation design decision](https://github.com/brunovicco/agent-runtime-boundaries-lab/blob/main/docs/adr/0008-ledger-pending-reservation.md)

[![Grafana trace showing the LangGraph delegation and the Agno specialist span](https://raw.githubusercontent.com/brunovicco/agent-runtime-boundaries-lab/main/docs/images/live-trace-grafana.png)](https://github.com/brunovicco/agent-runtime-boundaries-lab/blob/main/docs/images/live-trace-grafana.png)

For recovery within one runtime, [StateOps](https://github.com/brunovicco/stateops) uses Redis checkpoints, human review interrupts and replay. To follow a request across **three services**, [a2a-otel-kit](https://github.com/brunovicco/a2a-otel-kit) has an executable A2A-to-MCP example that checks that a private value stays out of exported telemetry. [Instrumentation example](https://github.com/brunovicco/a2a-otel-kit/blob/main/examples/end_to_end/README.md)

## Experimental evaluation

| Question | Comparison and finding |
| --- | --- |
| Does delegation to a smaller model pay off? | On the original synthetic replay, the estimated cost of using the smaller model directly was **91.1% lower on OpenAI and 85.3% lower on Anthropic** than delegating to it. Both strategies passed every check in three repetitions per provider. [Agent Context Bench · CSV](https://github.com/brunovicco/agent-context-bench/blob/main/benchmarks/controls-validation.csv) |
| Does better retrieval improve citations? | RAGForge compared ten configurations on a **60-question** financial regulation sample. RAPTOR led on Recall@5 across the 57 answerable questions. Summary-augmented chunking achieved the highest citation accuracy in the sample. [RAGForge · scorecard](https://github.com/brunovicco/ragforge/blob/main/docs/BENCHMARK-RESULTS.md) |
| What does a service boundary cost? | Agent Boundary Bench runs the same synthetic operation in-process, over HTTP and over A2A. A separate set compares MCP transports. The experiments isolate communication overhead from LLM inference latency. [Agent Boundary Bench · method](https://github.com/brunovicco/agent-boundary-bench/blob/main/docs/METHODOLOGY.md) |

## Projects by domain

| Domain | Implementations and examples |
| --- | --- |
| Customer service | After-sales in a Salesforce Developer Edition org and payments support with human escalation. [Aurora Agentforce](https://github.com/brunovicco/aurora-agentforce) · [Getnet Multi-Agent Support](https://github.com/brunovicco/getnet-multi-agent-support-v2) |
| Financial data | Experimental Open Finance consent flows and a synthetic credit desk with an auditable decision. [Open Finance BR MCP](https://github.com/brunovicco/openfinance-br-mcp) · [Multi-Agent Credit Desk](https://github.com/brunovicco/multi-agent-credit-desk) |
| Knowledge and infrastructure | Access control during enterprise retrieval, Bedrock RAG for software supply-chain analysis and agent execution in Docker. [Meridian](https://github.com/brunovicco/meridian) · [OpsLens](https://github.com/brunovicco/opslens) · [AI Agents on Docker Lab](https://github.com/brunovicco/ai-agents-on-docker-lab) |
| Identity and tools | Tool authorization across four agent frameworks and OAuth/OIDC client and server references for remote MCP. [Agentic Security Framework Lab](https://github.com/brunovicco/agentic-security-framework-lab) · [MCP Client](https://github.com/brunovicco/mcp-client-auth-template) · [MCP Server](https://github.com/brunovicco/mcp-server-auth-template) |
| Software delivery | Review of agent-generated changes, execution-result contracts and evidence-based validation. [Intent to Merge Governance](https://github.com/brunovicco/intent-to-merge-governance) · [engineering-loop-schemas](https://github.com/brunovicco/engineering-loop-schemas) · [Alicerce](https://github.com/brunovicco/alicerce) |
| Developer tooling | Reusable rules, hooks and architecture checks for Python projects. [Claude Code harness](https://github.com/brunovicco/claude-python-engineering-harness) · [Codex harness](https://github.com/brunovicco/codex-python-engineering-harness) |
