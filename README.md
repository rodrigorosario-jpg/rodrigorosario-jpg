<h1 align="center">Olá, eu sou o Rodrigo Rosario</h1>

<p align="center">
  <strong>Engenharia de dados e de software · Automação de processos · Integração entre sistemas</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/SEU-USUARIO"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-perfil-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:SEU-EMAIL@exemplo.com"><img alt="E-mail" src="https://img.shields.io/badge/E--mail-contato-555555?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://LINK-DO-PORTFOLIO"><img alt="Portfólio" src="https://img.shields.io/badge/Portf%C3%B3lio-ver-ff4a1c?style=flat-square"></a>
</p>

---

## Sobre mim

Trabalho na construção de soluções de dados e software para uma fintech de crédito, onde transformo processos manuais de cobrança, contratos e conciliação em fluxos automatizados, integrados e observáveis.

No dia a dia, eu:

- **modelo e entrego dados** em camadas (silver e gold) com dbt sobre Amazon Redshift, inclusive exports recorrentes para parceiros externos;
- **construo backends serverless** com Supabase (Edge Functions em Deno, PostgreSQL, RLS) e interfaces em TypeScript, React e Next.js;
- **integro sistemas** por APIs REST e SOAP, webhooks assinados com HMAC, filas de mensagens de WhatsApp e alertas no Slack;
- **automatizo rotinas** que antes dependiam de pessoas: agendadores, conferências diárias, reprocessamento de itens parados e idempotência;
- **uso IA no fluxo de engenharia**, com skills de desenvolvimento, revisão de código e testes que ajudei a documentar e adotar no time.

**Objetivo:** seguir crescendo em engenharia de dados e de software, em times que tratem dados como produto e valorizem automação, qualidade e decisões bem documentadas.

---

## Em números (set a dez/2026)

| Entregas integradas | Processos automatizados | Integrações externas | Repositórios |
| :---: | :---: | :---: | :---: |
| **85** | **12** | **10** | **4** |

<sub>Levantamento feito a partir do histórico Git dos projetos profissionais, que são privados. O impacto no negócio ainda não tem métrica e não está incluído aqui.</sub>

---

## Stack

Somente tecnologias com uso comprovado em código.

**Dados**

![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Amazon Redshift](https://img.shields.io/badge/Amazon%20Redshift-8C4FFF?style=flat-square&logo=amazonredshift&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Backend e aplicações**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Deno](https://img.shields.io/badge/Deno-000000?style=flat-square&logo=deno&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Drizzle ORM](https://img.shields.io/badge/Drizzle%20ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black)

**Integração e automação**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Slack](https://img.shields.io/badge/Slack%20webhooks-4A154B?style=flat-square&logo=slack&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![REST e SOAP](https://img.shields.io/badge/APIs-REST%20%C2%B7%20SOAP-555555?style=flat-square)

**Qualidade e entrega**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![JSON Schema](https://img.shields.io/badge/JSON%20Schema-000000?style=flat-square&logo=json&logoColor=white)

---

## Projetos em destaque

### Plano de formação em engenharia, com motor de validação

> Repositório público · [rodrigorosario-jpg/plano-de-formacao-engenharia](https://github.com/rodrigorosario-jpg/plano-de-formacao-engenharia)

**Problema.** Planos de estudo longos se perdem: ninguém confere pré-requisitos, revisa o que já foi visto ou mede se o conhecimento ficou.

**Abordagem.** Um currículo de cerca de 9 anos (28 módulos de nivelamento e 58 disciplinas) tratado como código. O Git é a fonte de verdade, os dados ficam em Markdown e YAML validados por JSON Schema versionado, e as decisões de arquitetura estão registradas em ADRs.

**Minha contribuição.** Autoria completa: modelagem dos dados, scripts em Python que validam pré-requisitos e portões, geram o progresso e o mapa de deficiências e agendam revisões, mais a suíte de testes e a pipeline de CI.

**Destaques**
- 16 scripts em Python e 233 testes com pytest, rodando no GitHub Actions a cada push;
- workflow com permissões mínimas e actions fixadas por commit;
- espelho público separado do repositório de estudo, publicado por PR.

`Python` `pytest` `JSON Schema` `YAML` `GitHub Actions`

### Automação de cobrança e protesto em uma fintech

> Código privado da empresa · sem link público

**Problema.** Envio de títulos a protesto, mensagens de cobrança e conferência de pagamentos dependiam de etapas manuais.

**Abordagem.** Edge Functions agendadas e acionadas por webhook, com eventos assinados por HMAC, integração com a central de protesto em cartório e com a plataforma de cobrança, e um resumo diário no Slack só com números agregados.

**Minha contribuição.** Desenho e implementação de ponta a ponta: geração e envio de remessas, receptor de eventos do cartório, varredura diária de retorno, agendador de mensagens de WhatsApp com rodada complementar e medição por modelo de mensagem.

`Supabase` `Deno` `PostgreSQL` `TypeScript` `n8n` `Slack`

### Produto de postergação de pagamento

> Código privado da empresa · sem link público

**Problema.** Clientes com dificuldade de pagar no vencimento precisavam de uma alternativa à inadimplência, sem esforço manual do time.

**Abordagem.** Oferta automática de postergação enviada por WhatsApp, com liga e horário configuráveis na tela, e uma rotina agendada que confere o pagamento de cada postergação.

**Minha contribuição.** A entrega de maior complexidade do período, do fluxo de oferta à conferência automática.

`Supabase` `TypeScript` `React` `n8n` `WhatsApp`

### Modelos de dados de cobrança e exports para parceiros

> Código privado da empresa · sem link público

**Problema.** Uma assessoria de cobrança externa precisava receber a carteira em atraso e os pagamentos com frequência e regras consistentes.

**Abordagem.** Modelos dbt em camadas silver e gold sobre Redshift, com exports de carteira (parcelas com mais de 30 dias de atraso) e de pagamentos, em cadência horária.

**Minha contribuição.** Modelagem, regras de atribuição entre operadoras e correções de particionamento que evitavam atraso inflado.

`dbt` `SQL` `Amazon Redshift`

---

## Estatísticas do GitHub

<p align="center">
  <img height="165" alt="Estatísticas do GitHub" src="https://github-readme-stats.vercel.app/api?username=rodrigorosario-jpg&show_icons=true&hide_border=true&theme=transparent&locale=pt-br" />
  <img height="165" alt="Linguagens mais usadas" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rodrigorosario-jpg&layout=compact&hide_border=true&theme=transparent&locale=pt-br" />
</p>

<sub>Os cartões contam só os repositórios públicos deste perfil. O trabalho profissional fica em repositórios privados da empresa e não aparece aqui.</sub>

---

## Vamos conversar

Tenho interesse em projetos de engenharia de dados, automação e integração entre sistemas, e em trocar ideias sobre uso de IA no fluxo de engenharia. O melhor caminho é pelo [LinkedIn](https://www.linkedin.com/in/SEU-USUARIO) ou pelo e-mail `SEU-EMAIL@exemplo.com`.

Obrigado pela visita.
