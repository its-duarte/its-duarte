# Olá, eu sou o Lucas Duarte 👋

**Engenheiro de IA júnior · Automação e IA aplicada ao atendimento ao cliente**
📍 Vila Velha, Espírito Santo, Brasil

Construo automações e soluções de IA que melhoram o atendimento ao cliente. Vim do atendimento e das vendas, então entendo a dor do cliente e as metas do negócio, não só a parte técnica.

[O que eu faço](#o-que-eu-faço) · [Projetos](#projetos-em-destaque) · [Stack](#stack) · [Como eu trabalho com IA](#como-eu-trabalho-com-ia) · [Contato](#vamos-conversar)

## O que eu faço

- 🧠 Workflows de automação no **n8n** e no **HubSpot**
- 📊 Análises com IA, como identificação de possíveis casos de churn e resumos de atendimentos
- 🧑‍💻 Assistente de IA pessoal que apoia atendentes na finalização de chats
- 🔁 Melhoria contínua da IA principal da empresa, com Machine Learning
- 🧩 **Custom Code** no HubSpot, com APIs, associações entre registros e tratamento de erros
- 🔎 Análise de dados e revisão de automações do CRM: segmentação, filas e motivos de contato

## Projetos em destaque

- **Plataforma de onboarding para time de suporte** (projeto interno, código privado): trilhas, quizzes, gamificação e painel de acompanhamento do time. React, TypeScript, Supabase, Vercel.
- **Automações de CRM e atendimento no HubSpot** (projeto interno, código privado): workflows, Custom Code e análises de dados para as áreas de suporte, onboarding e relacionamento. HubSpot, Node.js, Python, n8n, Slack.

### HubSpot na prática

| Frente | O que foi desenvolvido |
| --- | --- |
| 🎯 **Segmentação de clientes** | Matriz Nine Box que cruza receita e faturamento e classifica cada cliente em um de 9 grupos, com atualização diária |
| 🔀 **Roteamento de atendimento** | Regras para clientes prioritários, conversas reabertas, contatos proativos e atendimento fora do horário |
| 🧠 **Resumos com IA** | Histórico do cliente na abertura do chamado, resumo do atendimento no fechamento e resumos para onboarding e relacionamento |
| 🔗 **Qualidade dos dados** | Associação entre tickets, contatos e empresas por documento ou WhatsApp |
| 🚀 **Onboarding** | Agendamento de treinamentos, passagem entre times, contatos operacionais e sincronização de dados |
| 💬 **Retorno sobre a IA** | Avaliações negativas enviadas ao Slack, separando atendimentos da IA e de pessoas, com link para a conversa |
| ♻️ **Retenção** | Tarefas e tickets de cancelamento e reativação, e análise com IA de estornos |

**Análises que apoiam decisões**

- **Revisão da regra de prioridade:** comparei a regra do workflow com os dados do CRM e mapeei a diferença entre a classificação atual do cliente e a marcação de prioridade
- **Filas de atendimento:** medi a entrada de chamados por dia e por perfil de cliente, com as limitações da estimativa registradas
- **Motivos de contato:** comparei os assuntos dos clientes de maior valor com os da base geral para apontar oportunidades de prevenção
- **Dados para upsell:** levantei os módulos contratados e os campos que podem definir um cliente ativo, e descartei os que estavam vazios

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

Em breve: projetos públicos com demonstração.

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
