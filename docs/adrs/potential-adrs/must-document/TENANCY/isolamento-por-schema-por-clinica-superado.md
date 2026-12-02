# Potential ADR: Isolamento de dados por schema Postgres por clínica (SUPERADO)

**Module**: TENANCY
**Category**: Architecture / Security
**Priority**: Must Document (Score: 135; Step 0, infraestrutura de domínio crítica, base 70 + escopo 25 + custo de mudança 20 + conhecimento 20)
**Status provável na ADR formal**: Superseded (pelo ADR da unificação em `tenant_id`, arquivo `unificacao-em-schema-unico-com-tenant-id-e-escopo-global.md`)
**Date Identified**: 2026-12-01
**Janela da decisão**: 2019-04-02 (ata do kickoff) até 2019-05-17 (`47031f4`, último commit que completa a implementação). Endurecimentos posteriores do mesmo mecanismo: `6d40f5d` (2019-11-05), `827eee1` (2020-12-02). Vigente até 2022-06-28 (`827b1b7`).

---

## Existing ADR Context

Nenhum ADR existente. Relaciona-se com o potential ADR de unificação (mesmo módulo), que o supera.

## What Was Identified

Cada clínica tem um schema próprio no Postgres (`clinica_<slug>`), com as mesmas tabelas. O schema `public` guarda só `tenants` e `users`. Um middleware (`DefinirSchemaTenant`) lia a clínica do usuário logado e trocava o `search_path` da conexão. As migrations de clínica ficavam em `database/migrations/tenant` e rodavam com `tenants:migrate`; clínica nova nascia com `tenants:criar`.

Git: `3b304c1` ("wip tenancy", 2019-05-06), `7a4da6a` (migrations separadas e `search_path` no middleware, 2019-05-08), `797ec44` (`tenants:migrate`, 2019-05-10), `a9fcba1` (agenda ajustada, 2019-05-14), `47031f4` (`tenants:criar`, 2019-05-17). Implementação em cerca de duas semanas, dentro do prazo da ata (middleware e comando de migrar "até 10/05").

Este mecanismo existiu por 3 anos e 2 meses e foi removido em `827b1b7`. O código que o implementava só existe no histórico (ver caminhos abaixo). Por isso o registro vale como ADR histórico: explica por que o sistema nasceu assim e por que o `docs/ARQUITETURA.md` ainda descreve schema por clínica (documento desatualizado em relação ao HEAD).

## Rastro do porquê

- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3: o advogado da empresa (Dr. Otávio) recomendou isolar os dados de cada clínica "da forma mais forte que for viável", porque são dados de saúde (sensíveis na LGPD) e "um erro de programação" não deveria expor pacientes entre clínicas. Decidido: schema por clínica.
- `docs/ARQUITETURA.md`, seção "Banco de dados e clínicas": repete o motivo (LGPD, "um filtro esquecido numa consulta não tem como mostrar o paciente de outra clínica", orientação do advogado). É a mesma versão da ata; não é fonte independente. Está desatualizado em relação ao HEAD.
- Única versão de motivo encontrada. Não há divergência entre fontes sobre o porquê de 2019.

## Alternativas (só das fontes)

- Banco único com coluna `clinica_id` e filtro nas consultas. Descartada na ata de 2019-04-02 pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica".
- Nenhuma outra alternativa (banco por clínica, RLS) aparece em 2019. Needs Input: se foram consideradas, as fontes não dizem.

## Consequências (só das fontes)

- Rafael já previu na ata a necessidade de rodar migrations em todos os schemas e de criar schema para clínica nova (`tenants:migrate`, `tenants:criar`).
- Postmortem `docs/postmortems/2022-04-12-deploy-travado.md`: o tempo do deploy é a soma por schema. Com 380 schemas e cerca de 50 s por schema, `tenants:migrate` levou cerca de 5h30; código novo ficou no ar com schemas ainda não migrados e todas as 380 clínicas tiveram erro 500 em algum momento. Em 2020, com cerca de 60 clínicas, uma migration parecida levava cerca de 10 minutos "e ninguém percebeu a curva".
- Slack 2020-02-12: Rafael cita "em qual schema essa tabela ficaria" como dúvida contra a fila `database`. Slack 2021-02-18: a tabela `personal_access_tokens` ficou no schema da clínica e a API exigia slug da clínica no login e header `X-Clinica`. Ou seja, o modelo condicionou decisões vizinhas (fila, API).

## Needs Input

- Não há registro de quem decidiu além dos três presentes na ata (Helena, Rafael, Juliana), nem do parecer escrito do advogado. O que o advogado de fato disse é relato de segunda mão (Helena na ata).
- Não há dado sobre o número de clínicas em 2019 ou o custo operacional do modelo antes de 2022, exceto os números do postmortem.

## 3 Es

Estrutural: sim. Evidente: sim (outras decisões dependiam dele). Estável: sim, três anos. Passa. Como o modelo foi superado, a ADR formal deve nascer com status Superseded.

## Evidence Found in Codebase

Hashes conferidos com `git cat-file -e`: `3b304c1`, `7a4da6a`, `797ec44`, `a9fcba1`, `47031f4`, `6d40f5d`, `827eee1`, `827b1b7`.

Caminhos (nenhum existe no HEAD; todos existem em `827b1b7^` na `main`, conferido):
- `app/Http/Middleware/DefinirSchemaTenant.php` (trocava `search_path`)
- `app/Tenancy/GerenciadorSchemas.php` (`CREATE SCHEMA`, migrar com `--path=database/migrations/tenant`)
- `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`
- `database/migrations/tenant/*` (movidas para `database/migrations/` em `08fab1a`)

Existem no HEAD: `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php` (remove a coluna do schema) e `docs/ARQUITETURA.md` (ainda descreve o modelo antigo).

Impact Analysis: introduzido 2019-05-08; removido 2022-06-28; houve ao menos dois commits de manutenção do comando de migrar (`6d40f5d`, `827eee1`).

## Questions to Address in ADR (if created)

- Quem foi consultado além do advogado e o que ele escreveu?
- Foram avaliadas outras formas (banco por clínica, RLS) em 2019? (Needs Input)

## Related Potential ADRs

- `unificacao-em-schema-unico-com-tenant-id-e-escopo-global.md` (supera este).
