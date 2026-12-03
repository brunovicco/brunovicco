[← Perfil](./README.pt-BR.md) · **Português** · [English](./PORTFOLIO_ARCHITECTURE.md)

# Mapa de arquitetura do portfólio de IA

Como escolher o grau de autonomia de um assistente, autorizar uma chamada de modelo e recuperar uma execução interrompida? Cada seção acompanha uma dessas decisões até o código, o trace ou o experimento que permite examiná-la.

[Decisão](#escolha-da-arquitetura) · [Modelos](#execução-de-modelos) · [Agentes](#recuperação-de-agentes) · [Avaliação](#avaliação-experimental) · [Domínios](#projetos-por-domínio)

## Escolha da arquitetura

No exemplo de um **assistente de investimentos**, consultar uma posição, explicar um produto e executar uma operação têm requisitos diferentes de dados, previsibilidade e aprovação. O [ARCHITECT](https://github.com/brunovicco/architect-ai-framework) começa pelo objetivo e pelas restrições. A análise de sensibilidade mostra quais mudanças nos requisitos alterariam a recomendação. [Método e critérios](https://github.com/brunovicco/architect-ai-framework/blob/main/docs/FRAMEWORK.md)

Para investigar quanto controle dar ao modelo, o [Controlled Autonomy Lab](https://github.com/brunovicco/controlled-autonomy-lab) compara seis padrões em cenários de incidentes, de uma chamada com contexto até um agente que escolhe ferramentas.

## Execução de modelos

A aplicação envia ao [Governed LLM Gateway](https://github.com/brunovicco/governed-llm-gateway) o tipo de tarefa, o risco e a classificação dos dados. O [Policy Model Router](https://github.com/brunovicco/policy-model-router) determina o grupo de modelos permitido. O Gateway escolhe um deployment dentro desse grupo e mantém eventuais tentativas de recuperação no mesmo escopo.

```mermaid
flowchart TD
    G["Gateway recebe a chamada"] --> R{"Router autoriza um grupo?"}
    R -->|Não| D["Encerrar sem inferência"]
    R -->|Sim| E["Selecionar deployment elegível"]
    E --> P["Chamar provedor"]
    P --> T["Registrar execução e trace"]
```

Na requisição publicada, a política autorizou o grupo `balanced`. O Gateway escolheu um deployment NVIDIA e concluiu a chamada na primeira tentativa, em **1.644 ms**. O console permite relacionar a decisão de política, o modelo usado e o trace. A contabilização de gasto acumulado tem implementação própria e está fora do fluxo atual de atendimento. [Requisição no console](https://github.com/brunovicco/governed-llm-gateway#one-real-governed-request) · [Escopo do controle de gastos](https://github.com/brunovicco/governed-llm-gateway/blob/main/docs/project/SPEND_ACCOUNTING.md)

**Quem pode aprovar a execução?** O [Verifiable AI Governance](https://github.com/brunovicco/verifiable-ai-governance) acompanha uma aprovação independente até a emissão da autorização assinada e a verificação em tempo de execução. O [RegulaAI](https://github.com/brunovicco/regulated-ai-control-plane) mostra como uma política restringe dados, provedores e ferramentas em uma operação financeira sintética. Sua demonstração padrão roda localmente. [Percurso de uma aprovação](https://github.com/brunovicco/verifiable-ai-governance/blob/main/docs/demo/FIVE_MINUTE_WALKTHROUGH.md) · [Operação financeira simulada](https://github.com/brunovicco/regulated-ai-control-plane/blob/main/docs/DEMO.md)

## Recuperação de agentes

No [Agent Runtime Boundaries Lab](https://github.com/brunovicco/agent-runtime-boundaries-lab), o LangGraph controla o estado global. O especialista Agno recebe uma delegação por A2A e usa o Gateway para inferência. O PostgreSQL mantém dois registros. O **checkpoint** indica de onde retomar o fluxo. O **registro de efeitos** guarda a chave da delegação e o resultado, quando disponível.

| Estado da delegação | Comportamento na retomada |
| --- | --- |
| Resultado registrado | O orquestrador reutiliza o resultado para a mesma chave. |
| Tentativa registrada, resultado pendente | A chamada remota pode ter terminado antes da falha. Uma nova tentativa pode executar o especialista outra vez. |

**Uma execução registrada.** Com dados sintéticos de um comerciante, a chamada inicial levou **6,54 s**. A repetição com os mesmos identificadores recuperou o resultado em **85 ms**. O trace contém dois spans relacionados, do orquestrador LangGraph e do especialista Agno. [Registro das duas chamadas](https://github.com/brunovicco/agent-runtime-boundaries-lab/blob/main/docs/evidence/otel-live-run.json) · [Decisão sobre tentativas pendentes](https://github.com/brunovicco/agent-runtime-boundaries-lab/blob/main/docs/adr/0008-ledger-pending-reservation.md)

[![Trace no Grafana com os spans de delegação do LangGraph e atendimento pelo Agno](https://raw.githubusercontent.com/brunovicco/agent-runtime-boundaries-lab/main/docs/images/live-trace-grafana.png)](https://github.com/brunovicco/agent-runtime-boundaries-lab/blob/main/docs/images/live-trace-grafana.png)

Para examinar a recuperação em um único runtime, o [StateOps](https://github.com/brunovicco/stateops) usa checkpoints em Redis, interrupção para revisão humana e replay. Para seguir uma requisição entre **três serviços**, o [a2a-otel-kit](https://github.com/brunovicco/a2a-otel-kit) tem um exemplo executável que liga A2A a MCP e verifica se um valor privado ficou fora da telemetria exportada. [Exemplo de instrumentação](https://github.com/brunovicco/a2a-otel-kit/blob/main/examples/end_to_end/README.md)

## Avaliação experimental

| Pergunta | Comparação e resultado |
| --- | --- |
| Vale a pena delegar a um modelo menor? | No cenário sintético original, o custo estimado de usar o modelo menor diretamente foi **91,1% menor na OpenAI e 85,3% menor na Anthropic** do que o custo de delegar a ele. As duas estratégias passaram em todas as verificações nas três repetições por provedor. [Agent Context Bench · CSV](https://github.com/brunovicco/agent-context-bench/blob/main/benchmarks/controls-validation.csv) |
| Recuperar mais documentos melhora as citações? | O RAGForge comparou dez configurações em uma amostra de **60 perguntas** sobre regulação financeira. RAPTOR liderou em Recall@5 nas 57 perguntas respondíveis. A estratégia que acrescenta resumos aos trechos obteve a maior acurácia de citações na amostra. [RAGForge · resultados](https://github.com/brunovicco/ragforge/blob/main/docs/BENCHMARK-RESULTS.md) |
| Quanto custa atravessar uma fronteira de serviço? | O Agent Boundary Bench executa a mesma operação sintética em Python local, HTTP e A2A. Um segundo conjunto compara transportes MCP. Os experimentos isolam o custo de comunicação da latência de um LLM. [Agent Boundary Bench · método](https://github.com/brunovicco/agent-boundary-bench/blob/main/docs/METHODOLOGY.md) |

## Projetos por domínio

| Domínio | Implementações e exemplos |
| --- | --- |
| Atendimento | Pós-venda em uma organização Salesforce Developer Edition e suporte em pagamentos com encaminhamento humano. [Aurora Agentforce](https://github.com/brunovicco/aurora-agentforce) · [Getnet Multi-Agent Support](https://github.com/brunovicco/getnet-multi-agent-support-v2) |
| Dados financeiros | Consentimento de Open Finance em ambiente experimental e uma mesa de crédito sintética com decisão auditável. [Open Finance BR MCP](https://github.com/brunovicco/openfinance-br-mcp) · [Multi-Agent Credit Desk](https://github.com/brunovicco/multi-agent-credit-desk) |
| Conhecimento e infraestrutura | Permissões aplicadas durante a busca corporativa, RAG com Bedrock para investigar dependências de software e execução de agentes em Docker. [Meridian](https://github.com/brunovicco/meridian) · [OpsLens](https://github.com/brunovicco/opslens) · [AI Agents on Docker Lab](https://github.com/brunovicco/ai-agents-on-docker-lab) |
| Identidade e ferramentas | Autorização de ferramentas em quatro frameworks de agentes e referências de cliente e servidor para MCP remoto com OAuth/OIDC. [Agentic Security Framework Lab](https://github.com/brunovicco/agentic-security-framework-lab) · [MCP Client](https://github.com/brunovicco/mcp-client-auth-template) · [MCP Server](https://github.com/brunovicco/mcp-server-auth-template) |
| Entrega de software | Revisão de mudanças geradas por agentes, contratos para resultados de execução e validação com evidências. [Intent to Merge Governance](https://github.com/brunovicco/intent-to-merge-governance) · [engineering-loop-schemas](https://github.com/brunovicco/engineering-loop-schemas) · [Alicerce](https://github.com/brunovicco/alicerce) |
| Ambiente de desenvolvimento | Regras, hooks e verificações de arquitetura reutilizáveis em projetos Python. [Claude Code harness](https://github.com/brunovicco/claude-python-engineering-harness) · [Codex harness](https://github.com/brunovicco/codex-python-engineering-harness) |
