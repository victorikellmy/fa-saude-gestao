# FA-Saúde: portal de gestão do plano de saúde com agentes de IA

> **Repositório vitrine.** O código-fonte é privado e pertence à Fundação Pró-Tocantins. Aqui ficam a visão geral, a arquitetura e as decisões técnicas. Nenhum dado de beneficiário aparece aqui.

Portal interno do plano de saúde FA-Saúde. Ele reúne as rotinas de **auditoria médica, faturamento, consignação em folha e atendimento** num só lugar, lendo os dados do sistema de gestão do plano em modo somente leitura. Tem também uma **cadeia de agentes automáticos, com revisão por IA (Claude)**, que cuidam das mudanças mensais de mensalidade.

**Meu papel:** concebi e desenvolvi o sistema inteiro: integrações, regras, agentes, telas e implantação.

---

## ✨ Funcionalidades

| Área | O que faz |
|---|---|
| **Auditoria** | Auditoria de contas, auditoria mensal, fila de pendências e glosas |
| **Faturamento** | Fechamento de fatura, coparticipação e controle de pagamentos com anexos |
| **Beneficiários** | Consulta, movimentações cadastrais e emissão de carteirinha |
| **Consignação** | Conferência da consignação em folha e alertas de divergência |
| **Atendimento** | Atendimentos, protocolo de reembolso, consulta de guias e consulta financeira |
| **Tabelas de referência** | Consulta às tabelas de preço de medicamentos e materiais (Brasíndice e Simpro) |
| **Chamados de TI** | Abertura e acompanhamento de chamados, com anexos e notificações |
| **Monitoramento** | Acompanhamento dos bots e das rotinas automáticas |
| **Relatórios** | Relatórios gerenciais e financeiros em PDF |

---

## 🤖 Cadeia de agentes mensais

```mermaid
flowchart LR
    D[Agente de dependentes<br/>quem faz 19 ou 24 anos no mês] --> IA{Revisão por IA<br/>Claude}
    IA -->|só pode barrar casos estranhos| D2[Relação do mês]
    D2 --> F[Agente de faixa etária<br/>grupos que mudam de faixa]
    F --> C[Agente de consignação<br/>atualiza as parcelas no portal do governo]
    C --> R[Relatório para a coordenação]
```

| Agente | O que faz |
|---|---|
| **Dependentes** | Encontra no mês os dependentes que atingem a idade-limite (19 ou 24 anos, conforme o tipo), confere cada caso e grava a relação |
| **Faixa etária** | Depois do agente de dependentes, levanta os grupos familiares em que alguém muda de faixa etária e calcula o novo valor |
| **Consignação** | Atualiza os valores das parcelas no portal de consignação do governo estadual (o mapa das telas foi levantado só em modo leitura) |

**Como a IA entra, com segurança:**
- A regra de idade é aplicada **pelo código**. A IA **só pode barrar** casos estranhos, nunca incluir alguém; o sistema ignora qualquer parecer sobre quem não é candidato
- Para a API vão **só dados mínimos** (número interno, tipo, grau de parentesco, nascimento, idade e regra). **Nome, CPF e código do beneficiário não saem do servidor**
- A IA também escreve o resumo do relatório para a coordenação
- Os agentes de levantamento **só leem** o sistema de gestão do plano, e o valor vem sempre do cálculo em SQL, nunca da IA

---

## 🏗️ Arquitetura

```mermaid
flowchart LR
    U[Navegador] --> APP[Spring Boot<br/>Thymeleaf]
    APP -->|somente leitura - JDBC| ERP[(Banco do sistema<br/>de gestão do plano)]
    APP --> PG[(PostgreSQL<br/>dados próprios)]
    APP -->|SDK Java| CL[Claude API]
    APP -->|integração web| GOV[Portal de consignação]
    APP --> CACHE[Cache Caffeine]
```

- Integração **somente leitura** com o banco do sistema de gestão do plano, sem alterar os dados de origem
- Agendadores próprios para cada agente, executados em cadeia
- Cache com Caffeine nas consultas pesadas
- Agente de IA integrado com o **SDK Java oficial da Anthropic**

---

## 🔐 Segurança e LGPD

- Minimização de dados na IA: nenhum identificador pessoal é enviado
- A IA não tem poder de decisão para incluir pessoas, só para barrar
- Login com Spring Security e perfis de acesso
- Leitura somente leitura das bases de origem

---

## 🧪 Qualidade

- 20 arquivos de testes automatizados
- 36 telas Thymeleaf

---

## 🛠️ Stack

`Java 25` `Spring Boot` `Spring Security` `Thymeleaf` `JDBC` `Oracle` `PostgreSQL` `Caffeine` `Anthropic Java SDK (Claude)` `Jsoup` `OpenPDF`

---

Quer ver o sistema funcionando? Faço uma demonstração ao vivo mediante solicitação. Contato no [meu perfil](https://github.com/victorikellmy).
