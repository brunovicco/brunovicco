<div align="center">

🇧🇷 **Português** &nbsp;|&nbsp; 🇺🇸 [English](README.md)

![Bruno Vicco - Engenharia de IA](https://raw.githubusercontent.com/brunovicco/brunovicco/main/assets/social/github-profile-cover.png)

# Bruno Vicco

### Engenharia e arquitetura de soluções de IA

📍 Taubaté, São Paulo, Brasil &nbsp;|&nbsp; 🌍 Aberto a oportunidades internacionais e relocação

[![Technical articles](https://img.shields.io/badge/Artigos-EN_%2F_PT--BR-2465DB?style=flat&logo=readthedocs&logoColor=white)](https://brunovicco.github.io/technical-articles/)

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

Sou Associate Manager de AI Engineering na Avanade. Minha trajetória inclui 22 anos em serviços financeiros, com experiência em liderança de equipes, relacionamento com clientes e desenvolvimento de assistentes de IA. No Banco do Brasil, trabalhei com as áreas usuárias para entender quais perguntas um assistente no Teams precisava responder e como respeitar as permissões de quem consultava os dados.

No Itaú, reduzi o contexto médio de um assistente de investimentos de cerca de **70 mil para 3 mil tokens** ao incluir informações conforme a necessidade de cada consulta. Em outra instituição financeira, liderei a adoção de Claude Code e Claude Enterprise por cerca de **250 desenvolvedores e 150 usuários de negócio**.

## Projetos em destaque

| Projeto | Decisão de engenharia | Por onde começar |
| --- | --- | --- |
| [ARCHITECT](https://github.com/brunovicco/architect-ai-framework) | Quais partes de um assistente de investimentos precisam de um modelo? O exemplo permite alterar um requisito e ver quando a recomendação muda entre código determinístico, recuperação de documentos, workflow e agentes. | [Método de decisão](https://github.com/brunovicco/architect-ai-framework/blob/main/docs/FRAMEWORK.md) |
| [Agent Context Bench](https://github.com/brunovicco/agent-context-bench) | Quando compensa delegar? No cenário sintético original, o custo estimado de usar o modelo menor diretamente foi 91,1% menor na OpenAI e 85,3% menor na Anthropic do que o custo de delegar a ele. As duas abordagens passaram em todas as verificações nas três repetições por provedor. | [Resultados por estratégia (CSV)](https://github.com/brunovicco/agent-context-bench/blob/main/benchmarks/controls-validation.csv) |
| [Governed LLM Gateway](https://github.com/brunovicco/governed-llm-gateway) | Como explicar a escolha de um modelo? Uma requisição registrada mostra o grupo autorizado pela política, o modelo que atendeu a chamada, o número de tentativas e o ID do trace. | [Requisição registrada](https://github.com/brunovicco/governed-llm-gateway#one-real-governed-request) |
| [Verifiable AI Governance](https://github.com/brunovicco/verifiable-ai-governance) | Como uma aprovação limita o que um sistema pode executar? A demonstração acompanha uma solicitação sintética desde a política e a aprovação independente até a autorização assinada, a verificação em tempo de execução e o registro do resultado. | [Demonstração em cinco minutos](https://github.com/brunovicco/verifiable-ai-governance/blob/main/docs/demo/FIVE_MINUTE_WALKTHROUGH.md) |
| [RAGForge](https://github.com/brunovicco/ragforge) | Qual estratégia recupera evidências para responder sobre regulação financeira brasileira? O estudo publicado compara dez configurações em 60 perguntas. RAPTOR liderou em Recall@5, e a divisão em trechos enriquecidos com resumos obteve a maior acurácia de citações nessa amostra. | [Resultados do benchmark](https://github.com/brunovicco/ragforge/blob/main/docs/BENCHMARK-RESULTS.md) |
| [a2a-otel-kit](https://github.com/brunovicco/a2a-otel-kit) | Como rastrear uma requisição entre agentes e ferramentas? O exemplo acompanha um único trace do OpenTelemetry por três serviços via A2A e MCP e verifica se um valor privado ficou fora dos spans exportados. | [Exemplo de ponta a ponta](https://github.com/brunovicco/a2a-otel-kit/blob/main/examples/end_to_end/README.md) |

## Outros projetos por tema

- **Execução e recuperação de agentes** — Definição de qual framework controla o estado, retomada após falhas e custo de atravessar uma fronteira de processo ou protocolo. [Agent Runtime Boundaries Lab](https://github.com/brunovicco/agent-runtime-boundaries-lab) · [StateOps](https://github.com/brunovicco/stateops) · [Agent Boundary Bench](https://github.com/brunovicco/agent-boundary-bench).
- **Acesso a dados e ferramentas** — Aplicação de políticas em uma solicitação financeira sintética, servidor experimental para Open Finance Brasil e OAuth/OIDC para ferramentas MCP remotas. [RegulaAI](https://github.com/brunovicco/regulated-ai-control-plane) · [Open Finance BR MCP](https://github.com/brunovicco/openfinance-br-mcp) · [MCP Server Auth Template](https://github.com/brunovicco/mcp-server-auth-template).
- **Atendimento ao cliente** — Demonstração de pós-venda no Salesforce Developer Edition e desafio de suporte em pagamentos com RAG, ferramentas restritas ao cliente e encaminhamento para atendimento humano. [Aurora Agentforce](https://github.com/brunovicco/aurora-agentforce) · [Getnet Multi-Agent Support](https://github.com/brunovicco/getnet-multi-agent-support-v2).
- **Desenvolvimento de software com IA** — Evidências para revisar uma mudança proposta e verificações reutilizáveis em repositórios Python. [Intent to Merge Governance](https://github.com/brunovicco/intent-to-merge-governance) · [Claude Code harness](https://github.com/brunovicco/claude-python-engineering-harness) · [Codex harness](https://github.com/brunovicco/codex-python-engineering-harness).

[Mapa de arquitetura do portfólio](./PORTFOLIO_ARCHITECTURE.pt-BR.md) · [Artigos técnicos em português e inglês](https://brunovicco.github.io/technical-articles/)

<details>
<summary><strong>Certificações</strong></summary>

<br>

- [AWS Certified Generative AI Developer – Professional](https://www.credly.com/badges/3d9d178d-c69f-48ab-98f8-34e948356d21/public_url)
- AWS Certified AI Practitioner
- AWS Certified Cloud Practitioner
- Microsoft Certified: Azure Fundamentals
- CPA-20 ANBIMA

</details>
