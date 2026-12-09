<h1 align="center">Rodrigo Rosario</h1>

<p align="center">
  <strong>Engenheiro de software e dados · Arquitetura de sistemas financeiros · Automação e integrações</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/SEU-USUARIO"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-perfil-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:SEU-EMAIL@exemplo.com"><img alt="E-mail" src="https://img.shields.io/badge/E--mail-contato-555555?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://LINK-DO-PORTFOLIO"><img alt="Portfólio" src="https://img.shields.io/badge/Portf%C3%B3lio-ver-ff4a1c?style=flat-square"></a>
</p>

---

## Sobre

Projeto, construo e opero sistemas que sustentam a operação financeira de uma fintech de crédito B2B: crédito, cobrança, protesto, postergação de pagamento e gestão de contratos.

Fui responsável pela **arquitetura e pelo desenvolvimento de ponta a ponta de dois portais internos**, da modelagem de dados e das decisões de infraestrutura até as integrações externas, a observabilidade e a operação em produção. Meu trabalho fica na fronteira entre engenharia de software e engenharia de dados: os portais leem o data warehouse diretamente, e os modelos de dados que alimentam essas leituras também são meus.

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
React SPA (Vite, TanStack Query)
        │  HTTPS + JWT
        ▼
Supabase: Auth · PostgreSQL com RLS · Storage
        │
        ├── 42 Edge Functions (Deno), agendadas ou acionadas por webhook
        │      ├── protesto: geração de remessa, envio, leitura de retorno, conciliação, watchdog
        │      ├── cobrança: régua de WhatsApp, rodada complementar, medição por modelo
        │      ├── postergação: oferta automática e conferência de pagamento
        │      └── observabilidade: resumo diário e alertas no Slack
        │
        ├── Data warehouse (Redshift) lido direto, com usuário de serviço, TLS e timeout
        └── Integrações: central de protesto (SOAP e REST), plataforma de cobrança,
            WhatsApp via n8n, webhooks assinados com HMAC
```

**Decisões que tomei**

- **Backend serverless orientado a eventos.** Cada processo é uma função pequena com responsabilidade única, agendada ou acionada por webhook, o que deixa cada rotina implantável, testável e reversível de forma isolada.
- **Leitura direta do warehouse no lugar de uma ferramenta de BI intermediária.** Uma camada de acesso única, com usuário de serviço próprio (RBAC), TLS verificado e `statement_timeout`. Quando o warehouse falha, a função falha de forma visível, sem cair em uma fonte alternativa silenciosa.
- **Fuso horário como trava, não como sugestão.** Consultas que dependem da data recusam rodar sem fuso definido, porque um dia de diferença muda quais títulos vão a cartório.
- **Eventos assinados e idempotentes.** O produtor e o receptor de eventos de protesto usam assinatura HMAC, e as rotinas de reprocessamento são seguras para rodar mais de uma vez.
- **Schema versionado.** 49 migrations SQL, tipos gerados e regras de acesso aplicadas no banco por RLS.

**Escala do código:** cerca de 53 mil linhas nas Edge Functions, cerca de 500 arquivos no front-end e mais de 100 arquivos de teste (Vitest e testes em Deno).

`TypeScript` `React` `Supabase` `Deno` `PostgreSQL` `Redshift` `n8n` `Vitest`

### Portal de gestão de contratos (CLM)

> Código privado da empresa · arquitetura e desenvolvimento próprios

Portal que substituiu uma ferramenta comercial de assinatura: envia contratos para assinatura eletrônica, acompanha o status e recebe contratos vindos do CRM e de automações de documentos.

**Arquitetura**

- **Next.js (App Router) com Server Actions e Route Handlers**, Drizzle ORM e PostgreSQL em schema próprio, publicado na Vercel.
- **Sem login próprio.** O app só verifica a sessão emitida pela plataforma interna (cookie assinado em Ed25519) e aplica dois níveis de autorização: no proxy de toda requisição e em cada página e ação.
- **O portal não armazena contratos.** O PDF vai do navegador direto para o provedor de assinatura. O portal guarda só metadados, signatários, status e trilha de auditoria, o que reduz a superfície de dados sensíveis.
- **Fila de webhooks com trava e reprocessamento**, verificação de assinatura dos eventos e um cron a cada 5 minutos que recupera envios parados, com idempotência.
- **Controle de acesso por pasta**, com grupos, permissões efetivas e pedidos de acesso.
- **Qualidade:** 158 arquivos de teste com Vitest e Testing Library, testes de mutação com Stryker e lint com Biome.

`Next.js` `React` `TypeScript` `Drizzle ORM` `PostgreSQL` `Vercel` `Vitest` `Stryker`

### Modelos de dados de cobrança

> Código privado da empresa

Modelos dbt em camadas sobre Redshift que alimentam os portais e os parceiros externos: eventos de cobrança, acordos e promessas de pagamento, regras de atribuição entre operadoras de cobrança e exports recorrentes da carteira em atraso e dos pagamentos, em cadência horária.

`dbt` `SQL` `Amazon Redshift`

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
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![Drizzle ORM](https://img.shields.io/badge/Drizzle%20ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black)

**Plataforma e integração**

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

Tenho interesse em desafios de arquitetura de sistemas, engenharia de dados e automação de operações financeiras. O melhor caminho é pelo [LinkedIn](https://www.linkedin.com/in/SEU-USUARIO) ou pelo e-mail `SEU-EMAIL@exemplo.com`.
