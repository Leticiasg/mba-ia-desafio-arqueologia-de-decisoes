---
status: Superseded
date: 2019-04-02
superseded-by: ADR-013
depends-on: ADR-001
---

# ADR-003: Um schema do PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - superseded by [ADR-013](ADR-013-schema-unico-com-tenant-id.md)
  - depends on [ADR-001](ADR-001-postgresql-como-banco-de-dados.md)

## Contexto

O sistema ia guardar dados de saúde de pacientes, que a LGPD trata como dados sensíveis. No kickoff de 2019-04-02, Helena levou a orientação do advogado da empresa, Dr. Otávio: os dados de cada clínica deveriam ficar isolados uns dos outros "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica a outra.

A ata diz que ele "recomendou" isso, pelo relato da Helena. Needs Input: o texto do parecer, que nenhuma fonte traz.

## Opções consideradas

1. **Um schema por clínica no mesmo banco**, chamado `clinica_<slug>`, com as mesmas tabelas em cada um.
2. **Banco único com uma coluna `clinica_id` em cada tabela**, filtrada nas consultas. A ata descarta essa opção pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica".

Needs Input: se houve outras opções em 2019. Banco por clínica e Row Level Security só aparecem nas fontes em 2022, quando o modelo foi reavaliado.

## Decisão

Cada clínica ganha um schema próprio. O schema `public` guarda só o que é comum a todas: a tabela `tenants` e a `users`. A aplicação descobre a clínica pelo usuário logado e aponta a conexão para o schema certo em cada requisição. Com schemas separados, "uma consulta esquecida não enxerga outra clínica".

A implementação ficou com o Rafael e levou cerca de duas semanas. A Juliana ajustou a agenda (`a9fcba1`). As peças:

- o middleware `DefinirSchemaTenant` troca o `search_path` da conexão (`7a4da6a`);
- as migrations das tabelas de clínica passam para `database/migrations/tenant` e rodam em todos os schemas com `tenants:migrate` (`797ec44`);
- `tenants:criar` cadastra uma clínica nova com o schema e o usuário admin (`47031f4`, 2019-05-17).

## Consequências

### Positivas

- Dados de clínicas diferentes não dividem tabela (`docs/ARQUITETURA.md`).
- O mecanismo ficou pronto dentro do prazo do MVP. O Slack de 2019-05-14 registra o `search_path` e o `tenants:migrate` funcionando.

### Negativas

- Toda migration de tabela de clínica precisa rodar em cada schema, e toda clínica nova precisa de um schema criado. Rafael já apontava isso na ata.
- O tempo de deploy passou a crescer com o número de clínicas. Em 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, e as clínicas ainda não migradas ficaram com erro 500. Em 2020, com cerca de 60 clínicas, uma migration parecida levava uns 10 minutos (postmortem de 2022-04-12).
- O modelo pesou em decisões vizinhas:
  - a dúvida sobre em qual schema ficaria a tabela de jobs foi um dos motivos para não usar a fila no banco (Slack, 2020-02-12);
  - o app passou a mandar o slug da clínica no login e no header `X-Clinica` (Slack, 2021-02-18).
- O modelo foi substituído em 2022 pelo schema único com `tenant_id` ([ADR-013](ADR-013-schema-unico-com-tenant-id.md)) e removido em `827b1b7`. O `docs/ARQUITETURA.md` ainda o descreve como atual.

## Evidências

- Commits:
  - `3b304c1` (2019-05-06, wip tenancy);
  - `7a4da6a` (2019-05-08, migrations separadas e `search_path` no middleware);
  - `797ec44` (2019-05-10, `tenants:migrate`);
  - `a9fcba1` (2019-05-14);
  - `47031f4` (2019-05-17, `tenants:criar`);
  - `827b1b7` (2022-06-28, remove o schema por clínica).
- Arquivos que existiram até `827b1b7`: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php` e `app/Console/Commands/CriarTenant.php`. Também `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").
- Rastros:
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), que é a fonte do porquê. As fontes concordam no motivo (LGPD), mas não no que o advogado pediu. Na ata, ele recomendou isolar "da forma mais forte que for viável", e a reunião escolheu o schema. O `docs/ARQUITETURA.md` diz que o próprio isolamento por schema foi a orientação dele. Esta ADR adota a ata, escrita no dia da reunião.
  - `contexto/slack/arquitetura.md` (2019-05-14, 2020-02-12, 2021-02-18);
  - `docs/postmortems/2022-04-12-deploy-travado.md`;
  - `contexto/atas/2022-05-20-reuniao-tenancy.md`.
- A data é a da ata, primeiro registro da decisão. A implementação vai até `47031f4` (2019-05-17).
