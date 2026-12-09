<h1 align="center">Rodrigo Rosario</h1>

<p align="center">
  <strong>Engenharia de software e dados · Arquitetura e desenvolvimento de portais web, backends serverless e pipelines de dados</strong><br>
  <sub>TypeScript · Next.js · Supabase · dbt · Amazon Redshift · Airflow</sub>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rodrigo-rosario-880bb4245"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-perfil-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:rodrigorosario940@gmail.com"><img alt="E-mail" src="https://img.shields.io/badge/E--mail-contato-555555?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://LINK-DO-PORTFOLIO"><img alt="Portfólio" src="https://img.shields.io/badge/Portf%C3%B3lio-ver-ff4a1c?style=flat-square"></a>
</p>

---

## Sobre

Atuo como engenheiro de software e de dados em uma empresa de crédito B2B. Concebi a arquitetura e desenvolvi de ponta a ponta os **três portais que sustentam a operação**: o portal financeiro (crédito, cobrança e conciliação), o de gestão de contratos (CLM) e o de prevenção a fraude. Faço do modelo de dados e do backend às interfaces, integrações, observabilidade e operação em produção.

**Onde atuo**

- **Arquitetura de software:** desenho dos portais, das fronteiras entre serviços, do modelo de dados e das políticas de acesso (RLS), com decisões registradas e pensadas para evoluir.
- **Desenvolvimento full stack:** TypeScript, React e Next.js no front; Supabase (Edge Functions em Deno, PostgreSQL) e Drizzle ORM no back.
- **Integração entre sistemas:** APIs REST e SOAP, webhooks assinados com HMAC, mensageria por WhatsApp e alertas no Slack, com idempotência e reprocessamento.
- **Engenharia de dados:** modelos em camadas (silver e gold) com dbt sobre Amazon Redshift, orquestração com Airflow, análises de safra e exports recorrentes para parceiros.
- **Automação:** substituição de etapas manuais por rotinas agendadas, conferências diárias e fluxos orientados a eventos, incluindo um produto de postergação de pagamento com oferta automática por WhatsApp.
- **IA no fluxo de engenharia:** defini e levei para o time skills de desenvolvimento, revisão de código e testes.

**Como eu trabalho**

- Decisões de arquitetura documentadas, com o motivo, o rollback e o custo de cada escolha escritos ao lado do código.
- Automação com segurança de operação: idempotência, travas, reprocessamento, falha explícita e alertas em vez de erro silencioso.
- Testes como parte da entrega, inclusive testes de mutação onde a regra de negócio é crítica.
- Dados sensíveis protegidos por padrão: RLS, menor privilégio, segredos fora do código e relatórios só com números agregados.

---

## Arquitetura e projetos

### Portal financeiro de crédito e cobrança

> Código privado da empresa · arquitetura e desenvolvimento próprios

Plataforma interna que concentra a visão de crédito do cliente e automatiza o ciclo de cobrança: consulta consolidada por grupo empresarial, protesto em cartório, régua de mensagens, postergação de pagamento e indicadores de cobrança.

**Arquitetura**

```text
 USUÁRIOS: crédito · cobrança · financeiro · gestão
        │
        ▼
┌─ FRONT-END ── React SPA (Vite · TanStack Query · React Router · shadcn/Tailwind) ─────────┐
│  Visão do cliente  · Hub de cobrança · Protesto · Mensageria · Postergação · KPIs         │
│  Histórico de contato · Gestão de acessos · Configurações                                 │
└───────────────┬───────────────────────────────────────────────────────────────────────────┘
                │ HTTPS + JWT (sessão do Auth; papéis em user_roles)
                ▼
┌─ PLATAFORMA (Supabase) ───────────────────────────────────────────────────────────────────┐
│  Auth ──► PostgreSQL com RLS (60 policies, 49 migrations) ◄── Storage (documentos)        │
│           clientes · títulos · contatos · histórico · protesto_* · snapshots de KPI       │
│                                                                                           │
│  42 EDGE FUNCTIONS (Deno) ── módulos de domínio compartilhados em _shared/                │
│   ├─ Protesto     remessa ► envio ► leitura do retorno ► conciliação ► watchdog           │
│   ├─ Cobrança     lotes · régua automática · marcação · medição por modelo · conciliação │
│   ├─ Postergação  início · ativação · fechamento e conferência de pagamento               │
│   ├─ Exclusão     críticas · layout · motivo · situação do pedido                         │
│   ├─ Mensageria   régua de WhatsApp e rodada complementar                                 │
│   └─ Observab.    resumo diário, alertas e logs com dados sensíveis mascarados            │
│                                                                                           │
│  AGENDADOR (pg_cron)  conciliação a cada 30 min · notificações a cada 2 min ·             │
│                       watchdog diário de remessas paradas                                 │
└───────┬──────────────────────────────┬───────────────────────────────┬────────────────────┘
        │ leitura direta               │ eventos de saída              │ webhooks de entrada
        ▼                              ▼                               ▼
 DATA WAREHOUSE (Redshift)       CENTRAL DE PROTESTO             PLATAFORMA DE COBRANÇA
 usuário de serviço (RBAC),      SOAP e REST, remessas            eventos assinados (HMAC),
 TLS verificado, timeout,        e retornos                       idempotência, 4 endpoints
 fuso horário obrigatório                                         sem JWT só para webhooks
        │                              │                               │
        └──────────────┬───────────────┴───────────────┬───────────────┘
                       ▼                               ▼
              WhatsApp (via n8n)               Slack (alertas e resumo)
```

**Decisões que tomei**

- **Backend serverless orientado a eventos.** Cada processo é uma função pequena com responsabilidade única, agendada ou acionada por webhook, o que deixa cada rotina implantável, testável e reversível de forma isolada. A regra de negócio fica em módulos de domínio compartilhados, não espalhada nas funções.
- **Leitura direta do warehouse no lugar de uma ferramenta de BI intermediária.** Uma camada de acesso única, com usuário de serviço próprio (RBAC), TLS verificado e `statement_timeout`. Quando o warehouse falha, a função falha de forma visível, sem cair em uma fonte alternativa silenciosa.
- **Fuso horário como trava, não como sugestão.** Consultas que dependem da data recusam rodar sem fuso definido, porque um dia de diferença muda quais títulos vão a cartório.
- **Eventos assinados e idempotentes.** Produtor e receptor de eventos usam assinatura HMAC; só os endpoints de webhook dispensam o JWT, e as rotinas de reprocessamento são seguras para rodar mais de uma vez.
- **Segurança no banco, não só na tela.** RLS em todas as tabelas, papéis por usuário e logs com dados pessoais mascarados.
- **Schema versionado.** 49 migrations SQL e tipos gerados a partir do banco.

**Escala do código:** cerca de 53 mil linhas nas Edge Functions, cerca de 500 arquivos no front-end e mais de 100 arquivos de teste (Vitest e testes em Deno).

`TypeScript` `React` `Supabase` `Deno` `PostgreSQL` `pg_cron` `Redshift` `n8n` `Vitest`

### Contracts Hub: gestão de contratos (CLM)

> Código privado da empresa · arquitetura e desenvolvimento próprios

Portal que substituiu uma ferramenta comercial de assinatura: envia contratos para assinatura eletrônica, acompanha o status até o fim e recebe contratos vindos do CRM e de automações de documentos.

**Arquitetura**

```text
 ENTRADAS DE CONTRATO
   ① Portal: upload do PDF e posição da assinatura marcada na tela
   ② Automação de documentos: PDF em base64 por endpoint autenticado
   ③ CRM: o envio nativo do CRM é só registrado no portal
        │
        ▼
┌─ BORDA ── proxy em toda requisição ───────────────────────────────────────────────────────┐
│  verifica a sessão da plataforma interna (cookie assinado em Ed25519, sem login próprio)  │
└───────────────┬───────────────────────────────────────────────────────────────────────────┘
                ▼
┌─ APLICAÇÃO ── Next.js App Router (Server Components · Server Actions · Route Handlers) ────┐
│  requireUser / requireAdmin em cada página e ação · entrada validada com zod              │
│                                                                                           │
│  features/                                                                                │
│   ├─ contracts     criação, envio, status, signatários                                    │
│   ├─ integrations  cliente do provedor de assinatura (envelopes, timeout, erros tipados)  │
│   ├─ webhooks      verificação de assinatura, fila, tradução de evento em status          │
│   ├─ access        pastas, permissões efetivas, pedidos de acesso                         │
│   ├─ groups        grupos e times                                                         │
│   └─ audit         trilha de auditoria de toda leitura e mudança                          │
│                                                                                           │
│  /api/files/…  download autenticado: busca o PDF no provedor na hora, sem expor a URL     │
└───────┬──────────────────────────────┬───────────────────────────────┬────────────────────┘
        ▼                              ▼                               ▼
 PostgreSQL (schema próprio)     PROVEDOR DE ASSINATURA          CRON (Vercel, a cada 5 min)
 Drizzle ORM · contratos ·       PDF repassado em memória,       reprocessa webhooks parados,
 signatários · eventos de        nunca gravado no portal         com trava e idempotência
 webhook · audit_log · grupos         │
                                      ▼
                         webhooks de status ──► fila ──► "Assinado" só com todos os eventos
```

**Decisões que tomei**

- **Sem login próprio.** O app só verifica a sessão emitida pela plataforma interna e aplica dois níveis de autorização: no proxy de toda requisição e em cada página e ação.
- **O portal não armazena contratos.** O PDF passa pelo servidor em memória e segue na hora para o provedor de assinatura; o download é buscado no provedor a cada acesso e auditado. O portal guarda só metadados, signatários, status e trilha de auditoria.
- **O status é a superfície de maior risco.** Um contrato pela metade mostrado como assinado é o erro mais caro, então a tradução de eventos em status é isolada, testada e só avança com evidência do provedor.
- **Webhooks em fila**, com verificação de assinatura, trava contra processamento duplo e um cron que recupera eventos parados.
- **Qualidade:** 158 arquivos de teste com Vitest e Testing Library, testes de caracterização nos webhooks, testes de mutação com Stryker e lint com Biome.

`Next.js` `React` `TypeScript` `Drizzle ORM` `PostgreSQL` `Vercel` `zod` `Vitest` `Stryker`

### Argus: portal de prevenção e apuração de fraude

> Código privado da empresa · arquitetura e desenvolvimento próprios

Portal que organiza todo o ciclo de uma suspeita de fraude: abertura da ocorrência, investigação, inteligência sobre padrões, alçada de aprovação e relatórios.

**Arquitetura**

```text
 ORIGENS DA SUSPEITA
   cadastro manual · importação em lote · plataforma de cobrança (endpoint com segredo)
        │
        ▼
┌─ FRONT-END ── TanStack Start (React, rotas tipadas, SSR) ─────────────────────────────────┐
│  Dashboard · Ocorrências · Casos · Documentos · Fraude nova / em andamento / histórico    │
│  Importação com prévia · Inteligência (grafo) · Padrões · Relatórios · Configurações      │
└───────────────┬───────────────────────────────────────────────────────────────────────────┘
                │ server functions (createServerFn)
                ▼
┌─ SERVIDOR ── middleware de autenticação em toda função · entrada validada com zod ────────┐
│                                                                                           │
│  FLUXO DO CASO                                                                            │
│   ocorrência ─► investigação ─► alçada por grupo e nível ─► decisão ─► feedback ao cliente │
│                                 (crédito, jurídico...)                 (gerado por IA só   │
│                                                                         após a conclusão) │
│  IMPORTAÇÃO EM LOTE   arquivo ─► prévia ─► aprovação ou cancelamento ─► 1 processo/linha  │
│                                                                                           │
│  INTELIGÊNCIA                                                                             │
│   atributos normalizados (só dígitos em CNPJ, telefone, CEP; texto normalizado)           │
│   ─► grafo de casos (graphology), arestas pesadas por atributos compartilhados:           │
│      CNPJ · telefone · e-mail · endereço · CEP · fornecedor · vendedor                    │
│   ─► comunidades por Louvain ─► possíveis redes de fraude, visualizadas em grafo de força  │
└───────┬──────────────────────────────┬───────────────────────────────┬────────────────────┘
        ▼                              ▼                               ▼
 Supabase: PostgreSQL com RLS     DATA WAREHOUSE                  Slack
 79 migrations · 149 policies ·   pedidos, notas fiscais e        alertas por etapa
 26 funções security definer ·    fornecedores ligados ao caso
 Storage com o arquivo original   (Edge Function de busca)
 para auditoria
```

**Decisões que tomei**

- **Regras de negócio no banco.** Quem pode decidir cada etapa da alçada é garantido por RLS e funções `security definer`, não só pela tela; o histórico registra quem decidiu e quando.
- **Inteligência explicável.** Cada ligação no grafo mostra o atributo que a criou, então o analista vê por que dois casos foram agrupados, e não só um score.
- **IA com limite claro.** O texto de retorno ao cliente só é gerado depois que a apuração termina, e o analista edita o texto antes de usá-lo.
- **Integrações por segredo de servidor.** Os endpoints públicos que recebem casos de outros sistemas exigem segredo e respondem 404 sem ele.

**Escala do código:** cerca de 37 mil linhas, 79 migrations SQL e 149 regras de acesso com RLS.

`TypeScript` `React` `TanStack Start` `Supabase` `PostgreSQL` `Graphology` `Louvain` `Redshift`

### Dados em arquitetura medalhão

> Código privado da empresa · contribuição no domínio de cobrança

O data warehouse da empresa segue a arquitetura medalhão em dbt sobre Redshift, com cerca de 1.400 modelos:

**Arquitetura**

```text
Fontes: bancos transacionais (Zero-ETL), plataforma de cobrança, CRM,
        analytics de produto, atendimento e planilhas (ingestão dlt)
        │
        ▼
Bronze / Staging (views)
        │   dado bruto limpo, renomeado e tipado, uma pasta por fonte
        ▼
Silver (tabelas)
        │   dado padronizado por fonte e tópico: pedidos, pagamentos,
        │   crédito, eventos de cobrança, acordos e promessas
        ▼
Gold (tabelas)
        │   produtos analíticos por área de negócio: cobrança, crédito,
        │   finanças, operações, pricing, jurídico
        │
        ├── Portais internos: leitura direta, com usuário de serviço e TLS
        ├── Parceiros externos: exports recorrentes em cadência horária
        └── Analytics e camada semântica de métricas

Orquestração: Airflow, um job por cadência (10 min, 30 min, 2 h, diário)
              e um job por fonte ao fim de cada carga
Qualidade:    testes de PK na cadência, suíte de qualidade diária com
              relatório no Slack e testes unitários no CI
Segurança:    grants por camada e Row Level Security nativo do Redshift
```

Atuo principalmente nas camadas **silver** e **gold** do domínio de cobrança, que alimentam os portais acima e os parceiros externos:

- **Silver:** padronização dos eventos da plataforma de cobrança, como acordos, promessas de pagamento e pagamentos.
- **Gold:** regras de negócio, como a atribuição de pagamento entre operadoras de cobrança, e exports recorrentes da carteira em atraso e dos pagamentos, em cadência horária.
- **Qualidade:** correção de particionamento em janelas analíticas, que evitou atraso inflado nos exports.

Os portais consomem a camada gold diretamente, sem ferramenta de BI no meio, o que mantém uma única fonte de verdade entre os dados analíticos e a operação.

**Documentação como código**

Cada modelo tem um `.yml` versionado ao lado do SQL, no mesmo PR que muda o schema. O arquivo traz a descrição do modelo e de cada coluna em português, os testes de chave primária e, nas regras de negócio críticas, testes unitários com dados sintéticos. A documentação é gerada pelo `dbt docs` e publicada a cada merge na `main`. Exemplo ilustrativo, com nomes genéricos:

```yaml
version: 2

models:
  - name: fact_export_pagamentos
    description: >
      Pagamentos de parcelas enviados ao parceiro de cobrança,
      uma linha por evento de pagamento. Atualizado em cadência horária.
    columns:
      - name: pagamento_id
        description: Identificador único do evento de pagamento.
        data_tests:
          - unique
          - not_null
      - name: parcela_id
        description: Parcela quitada ou amortizada pelo pagamento.
      - name: operadora
        description: Operadora de cobrança a quem o pagamento é atribuído.
      - name: valor_pago
        description: Valor pago no evento, em reais.
      - name: pago_em
        description: Data e hora do pagamento, no fuso de São Paulo.

unit_tests:
  - name: atribui_pagamento_a_operadora_da_promessa_mais_recente
    model: fact_export_pagamentos
    given:
      - input: ref('fact_promessas_pagamento')
        rows:
          - {parcela_id: 1, operadora: "A", prometido_em: "2026-09-01"}
          - {parcela_id: 1, operadora: "B", prometido_em: "2026-09-05"}
    expect:
      rows:
        - {parcela_id: 1, operadora: "B"}
```

`dbt` `SQL` `YAML` `Amazon Redshift` `Airflow` `dlt` `Arquitetura medalhão`

---

## Em números (set a dez/2026)

| Entregas em produção | Processos automatizados | Integrações externas | Sistemas |
| :---: | :---: | :---: | :---: |
| **85** | **12** | **10** | **4** |

<sub>Levantamento a partir do histórico Git dos projetos, que são privados. Os números de impacto no negócio ainda não foram medidos e não estão incluídos.</sub>

---

## Stack

**Software**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Deno](https://img.shields.io/badge/Deno-000000?style=flat-square&logo=deno&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Dados**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Amazon Redshift](https://img.shields.io/badge/Amazon%20Redshift-8C4FFF?style=flat-square&logo=amazonredshift&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![Medalhão](https://img.shields.io/badge/Arquitetura-medalh%C3%A3o-B08D57?style=flat-square)
![Drizzle ORM](https://img.shields.io/badge/Drizzle%20ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black)

**Plataforma e integração**

![TanStack](https://img.shields.io/badge/TanStack%20Start-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![APIs](https://img.shields.io/badge/APIs-REST%20%C2%B7%20SOAP%20%C2%B7%20Webhooks-555555?style=flat-square)

**Qualidade**

![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Stryker](https://img.shields.io/badge/Stryker-mutation%20testing-E74C3C?style=flat-square)
![Biome](https://img.shields.io/badge/Biome-60A5FA?style=flat-square&logo=biome&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Contato

Gosto de trocar ideias sobre arquitetura de software, engenharia de dados e automação. Fale comigo pelo [LinkedIn](https://www.linkedin.com/in/rodrigo-rosario-880bb4245) ou pelo e-mail `rodrigorosario940@gmail.com`.
