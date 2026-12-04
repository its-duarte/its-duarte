<div align="center">

# Olá, eu sou o Lucas Duarte 👋

**Engenheiro de IA júnior · Automação e IA para facilitar e automatizar toda a operação da infraestrutura**

Construo agentes de IA com guardrails e automações em n8n e HubSpot que tiram o trabalho manual e repetitivo da operação — com supervisor, subagentes especialistas e testes antes de publicar.

📍 Vila Velha, ES · 💬 [LinkedIn — Lucas Duarte](https://www.linkedin.com/in/lucas-duarte-44415430b/)

![Agentes de IA](https://img.shields.io/badge/Agentes_de_IA-111111?style=for-the-badge)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?style=for-the-badge&logo=hubspot&logoColor=white)

[O que eu faço](#o-que-eu-faço) · [Projetos](#projetos-em-destaque) · [Agentes no n8n](#agentes-de-ia-no-n8n) · [HubSpot](#hubspot-na-prática) · [Stack](#stack) · [Como eu trabalho com IA](#como-eu-trabalho-com-ia) · [Contato](#vamos-conversar)

</div>

---

## O que eu faço

- 🧠 Workflows de automação no **n8n** e no **HubSpot**
- 🤖 **Agentes de IA** com supervisor, subagentes especialistas, guardrails
- 📊 **Análises com IA**, como identificação de possíveis casos de churn e resumos de atendimentos
- 🧑‍💻 **Assistente de IA pessoal** que apoia toda a empresa no funcionamento do sistema ERP
- 🔁 Melhoria contínua da IA principal da empresa, com Machine Learning e criação de novas IA's de funcionalidades que vão ter contato com cliente final
- 🧩 **Custom Code** no HubSpot, com APIs, associações entre registros e tratamento de erros
- 🔎 Análise de dados e revisão de automações do CRM: segmentação, filas e motivos de contato

## Projetos em destaque

- **Plataforma de onboarding para time de suporte** (projeto interno, código privado): trilhas, quizzes, gamificação e painel de acompanhamento do time. React, TypeScript, Supabase, Vercel.
- **Automações de CRM e atendimento no HubSpot** (projeto interno, código privado): workflows, Custom Code e análises de dados para as áreas de suporte, onboarding e relacionamento. HubSpot, Node.js, Python, n8n, Slack.
- **Agentes de IA no n8n** (projeto interno, código privado): supervisor com subagentes, guardrails, agentes que consultam o CRM. n8n, HubSpot API, JavaScript.

### Agentes de IA no n8n

Trabalho feito com desenvolvimento assistido por IA: eu defino o problema, as regras e o que pode ser publicado.

| Frente | O que foi desenvolvido | Status |
| --- | --- | --- |
| 🛡️ **Guardrail de escopo** | O agente principal responde só sobre o negócio e recusa assuntos de fora | Publicado e testado |
| 🧭 **Supervisor e subagentes** | Regras de quando chamar o especialista, o que enviar a ele e como usar a resposta, com citação da fonte e sem inventar links | Publicado |
| 📚 **Subagente com base de conhecimento** | Revisão do prompt de um especialista que consulta a documentação oficial e avisa quando não encontra a resposta | Prompt revisado |
| 📉 **Analista de risco de negócios** | Agente que cruza negócio, contatos, notas, chamadas, reuniões e tarefas do CRM | Rascunho, testado com dados reais |
| 🤝 **Preparador de reuniões comerciais** | Agente que reúne o histórico do cliente no CRM antes da conversa | Rascunho, testado com dados reais |
| 🔄 **Do HubSpot para o n8n** | Mapeamento de 8 agentes: 2 recriados no n8n e 3 de análise de carteira com a arquitetura desenhada | Em andamento |

**Como o agente principal decide**

```mermaid
flowchart LR
    A[Pergunta no Slack] --> B{Está no escopo?}
    B -- Não --> C[Recusa e explica o que pode fazer]
    B -- Sim --> D[Supervisor]
    D --> E[Base de conhecimento]
    D --> F[Subagente especialista]
    E --> G[Resposta com fonte ou limite declarado]
    F --> G
```

**Melhorias e correções**

- **Consultas com limite:** as ferramentas dos novos agentes só leem o CRM e limitam os resultados de cada busca, para não sobrecarregar o n8n
- **Cálculo fora da conversa:** nos agentes de carteira, desenhei o HubSpot para calcular os sinais e o agente para ler só o resultado
- **Prompt íntegro:** o editor alterava nomes técnicos nas instruções ao salvar; a causa foi encontrada e o texto, corrigido
- **Diagnóstico de plataforma:** investigação do aviso de publicação que reaparecia e não afetava a versão em uso

### HubSpot na prática

| Frente | O que foi desenvolvido |
| --- | --- |
| 🎯 **Segmentação de clientes** | Matriz Nine Box que cruza receita e faturamento e classifica cada cliente em um de 9 grupos, com atualização diária |
| 🔀 **Roteamento de atendimento** | Regras para clientes prioritários, conversas reabertas, contatos proativos e atendimento fora do horário |
| 🧠 **Resumos com IA** | Histórico do cliente na abertura do chamado, resumo do atendimento no fechamento e resumos para onboarding e relacionamento |
| 🔗 **Qualidade dos dados** | Associação entre tickets, contatos e empresas por documento ou WhatsApp |
| 🚀 **Onboarding** | Agendamento de treinamentos, passagem entre times, contatos operacionais e sincronização de dados |
| 💬 **Retorno sobre a IA** | Avaliações negativas enviadas ao Slack e criação de card no Notion para acompanhamento de melhoria contínua, separando atendimentos da IA e de pessoas, com link para a conversa |
| ♻️ **Retenção** | Tarefas e tickets de cancelamento e reativação, e análise com IA de estornos |

**Análises que apoiam decisões**

- **Revisão da regra de prioridade:** comparei a regra do workflow com os dados do CRM e mapeei a diferença entre a classificação atual do cliente e a marcação de prioridade
- **Filas de atendimento:** medi a entrada de chamados por dia e por perfil de cliente, com as limitações da estimativa registradas
- **Motivos de contato:** comparei os assuntos dos clientes de maior valor com os da base geral para apontar oportunidades de prevenção
- **Dados para upsell:** levantei os módulos contratados e os campos que podem definir um cliente ativo, e descartei os que estavam vazios

**Workflows de churn e upsell** · corrigidos, desligados e aguardando validação com dados reais

São três workflows com Custom Code, que preparam sinais de risco e de oportunidade para os agentes de IA. O que a revisão corrigiu:

- **Regra conferida com casos reais:** uma etapa tratada como aberta era, na prática, fechada, e o indicador ficaria sempre em zero; a regra foi refeita a partir da sequência real dos tickets
- **Gatilho mais seguro:** a versão anterior podia inscrever todos os tickets ao ser ligada; a nova reage só às etapas e aos pipelines relevantes
- **Dados no formato certo:** gravação pelos valores internos do CRM, e não pelos nomes exibidos na tela
- **Saída e retorno de clientes:** quem cancela e volta não fica marcado como perdido para sempre
- **Menos carga na API:** o cálculo de churn lê os tickets em lote, com limite por empresa
- **Conferência:** testes locais com casos simulados e checksum do código antes de gravar

**Como uma mudança é feita com segurança**

```mermaid
flowchart LR
    A[Ler o workflow atual] --> B[Salvar backup]
    B --> C[Criar script e Custom Code]
    C --> D[Testar localmente]
    D --> E[Aplicar com aprovação]
    E --> F[Ler de novo e conferir]
```

Workflows novos são criados desligados e só são ativados com autorização. Cada Custom Code tem uma descrição com entradas, saídas, APIs usadas e comportamento em caso de erro.

### Projetos públicos

Versões genéricas, escritas do zero com apoio de IA e com dados fictícios, para demonstrar tipos de solução que desenvolvi. Todas têm testes.

| Projeto | O que demonstra |
| --- | --- |
| 🎯 [hubspot-nine-box](https://github.com/its-duarte/hubspot-nine-box) | Segmentação de clientes em uma matriz Nine Box |
| 🔗 [hubspot-company-matcher](https://github.com/its-duarte/hubspot-company-matcher) | Associação segura de empresas por CPF, CNPJ ou telefone |
| 🧠 [hubspot-ticket-history-ai](https://github.com/its-duarte/hubspot-ticket-history-ai) | Preparo de históricos para resumos com IA |
| 🔀 [hubspot-support-routing](https://github.com/its-duarte/hubspot-support-routing) | Roteamento de atendimento com decisões explicáveis |
| 🛡️ [hubspot-workflow-safe-update](https://github.com/its-duarte/hubspot-workflow-safe-update) | Alteração de workflows com simulação, backup e conferência |
| 🚨 [n8n-alerta-agente-slack](https://github.com/its-duarte/n8n-alerta-agente-slack) | Alerta de um agente no Slack, com IDs vindos do atendimento, não da IA |
| 🧭 [guardrails-ia-suporte](https://github.com/its-duarte/guardrails-ia-suporte) | Guardrails em que a IA declara a decisão e o código confere |
| 🔎 [n8n-agente-crm-leitura](https://github.com/its-duarte/n8n-agente-crm-leitura) | Agente que só consulta o CRM, com limite em cada busca |
| 📈 [sinais-crm-para-agentes](https://github.com/its-duarte/sinais-crm-para-agentes) | Sinais de risco e oportunidade calculados antes da conversa |

## Stack

**Automação e IA**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?style=flat-square&logo=hubspot&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111111?style=flat-square&logo=modelcontextprotocol&logoColor=white)

**Integrações e Custom Code, com desenvolvimento assistido por IA**

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![HubSpot API](https://img.shields.io/badge/HubSpot_API-FF7A59?style=flat-square&logo=hubspot&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square)

**Web, com desenvolvimento assistido por IA**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-1C1C1C?style=flat-square&logo=supabase&logoColor=3FCF8E)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)

## Como eu trabalho com IA

Uso agentes de IA como time de desenvolvimento, e a decisão continua comigo:

| Etapa | O que acontece |
| --- | --- |
| 1. Conversa | Digo o problema e o porquê; a IA investiga o que já existe e me mostra opções |
| 2. Desenho | A solução vira um documento curto, que eu aprovo antes de qualquer código |
| 3. Plano | O desenho vira tarefas pequenas, cada uma com o teste que a prova |
| 4. Execução | Agentes implementam; os testes falham antes e passam depois |
| 5. Revisão | Outro agente revisa o trabalho, com atenção a segurança |
| 6. Publicação | Banco, servidor e site, um passo por vez, cada um com a minha confirmação |

**O que já apliquei nesse fluxo**

- **Skills de agente:** brainstorming, escrita e execução de planos, revisão de código e design de interface
- **Conectores (MCP):** banco de dados, hospedagem e mensageria operados direto pelo agente
- **Contexto da IA:** instruções do projeto, memória entre sessões e decisões registradas por escrito
- **Segurança:** login com Google restrito por domínio, regras de acesso no banco e nenhum segredo no navegador

<details>
<summary><b>Um modelo de pedido que uso com agentes de IA</b></summary>

```text
Contexto: quem usa, o que existe hoje e por que isso importa.
Objetivo: o resultado que quero ver funcionando.
Regras: o que não pode mudar e o que precisa de confirmação.
Prova: como vamos saber que funcionou (teste, print, número).
Antes de codar: me mostre as opções e a sua recomendação.
```

</details>

<details>
<summary><b>Um modelo de contexto de projeto para a IA</b></summary>

```markdown
# O projeto
Uma frase sobre o que é e para quem.

# Como rodar e testar
Os comandos que provam que nada quebrou.

# Regras
- Padrões de código e de texto
- O que nunca vai para o repositório (chaves, dados pessoais)
- O que sempre pede confirmação (publicar, apagar, enviar)

# Decisões já tomadas
O que foi escolhido, por quê, e o custo se estiver errado.
```

</details>

## Idiomas

🇧🇷 Português (nativo) · 🇺🇸 Inglês (intermediário)

## Vamos conversar?

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/lucas-duarte-44415430b/)
