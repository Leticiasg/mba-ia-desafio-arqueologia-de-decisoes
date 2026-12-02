# ADR-XXX: PostgreSQL como banco de dados da aplicação

**Status:** Proposed
**Date:** 2019-04-01

## Contexto

O Horalis é um monólito Laravel com prazo de três meses para o MVP (ata do kickoff, seção 1 e 2). Desde o primeiro commit o banco é PostgreSQL: o `docker-compose.yml` do commit inicial já traz `postgres:11` e o `.env.example` já traz `DB_CONNECTION=pgsql`.

A ata do kickoff de 2019-04-02 registra a escolha só como descrição, na lista de "outros pontos de stack": "Banco: Postgres (o Rafael já deixou configurado)". A ata não dá motivo e não cita alternativa para o banco. A mesma ata atribui ao Rafael Lima a responsabilidade pelo "banco" e pelo isolamento por clínica.

Decisões posteriores passaram a depender de recursos do Postgres. Em 2019, o isolamento por um schema por clínica, com troca do `search_path` por requisição (ata do kickoff, seção 3; `docs/ARQUITETURA.md`). Em 2022, na reunião de tenancy, o Row Level Security do Postgres foi avaliado e descartado como base da unificação em schema único.

Em produção o banco passou a ser um Postgres gerenciado na AWS (RDS), uma instância (postmortem de 2022-04-12; Slack `arquitetura`, 2021-06-07).

## Opções consideradas

1. PostgreSQL (adotada).
2. Needs Input: quais alternativas foram consideradas para o banco (por exemplo MySQL, comum no ecossistema Laravel). Nenhuma fonte cita alternativa.

## Decisão

PostgreSQL como banco da aplicação, em desenvolvimento e produção.

Motivo: Needs Input: por que Postgres. A única fonte, a ata do kickoff, diz que o Rafael "já deixou configurado", o que descreve o estado do ambiente e não o motivo.

Fato registrado nas fontes sobre o que depende do Postgres: o isolamento por schema por clínica (ata do kickoff, seção 3) e a avaliação de RLS em 2022 (ata de tenancy, opção c). As fontes não dizem que esses recursos motivaram a escolha do banco.

As trocas de versão no compose (11 para 13 em `ea99585`, 15 em `3962b4f`, 16 em `c83bd4a`) e a tag fixa `16.15-alpine` em `989d7cc` são commits de manutenção, sem registro de motivo nas fontes.

## Consequências

Positivas
- Os schemas por clínica (2019) foram possíveis com o banco escolhido (ata do kickoff, seção 3; `docs/ARQUITETURA.md`).
- O ambiente de desenvolvimento usa o mesmo motor que a produção (compose e RDS).

Negativas
- A persistência inteira e o desenho de tenancy ficam acoplados ao Postgres (fontes: `docs/ARQUITETURA.md`; ata de tenancy de 2022).
- Needs Input: versão do RDS em produção e política de upgrade. O compose fixa 16.15; o Slack de 2024-02-07 registra uma atualização do RDS (10 min de indisponibilidade) sem dizer a versão.

## Evidências

Commits (conferidos com `git cat-file -e`):
- `c5c258b` (2019-04-01): `postgres:11` no compose e `DB_CONNECTION=pgsql` no `.env.example`.
- `ea99585` (2022-01-18): postgres 13.
- `3962b4f` (2023-04-11): postgres 15.
- `c83bd4a` (2024-05-14): postgres 16.
- `989d7cc` (2025-11-18): tag fixa das imagens do compose.
- `5bedfc9` (2025-10-14): testes usam o banco `horalis_test`.

Arquivos:
- `docker-compose.yml` (HEAD, `postgres:16.15-alpine`)
- `.env.example` (HEAD)
- `docker/postgres/criar-banco-testes.sql` (HEAD)
- `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas")

Rastros do porquê:
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2 (escolha sem motivo) e seção 3 (schema por clínica).
- `contexto/atas/2022-05-20-reuniao-tenancy.md`, opção (c) (RLS do Postgres descartado: conflito com pool de conexões e falta de domínio do time).
- `docs/postmortems/2022-04-12-deploy-travado.md` (Postgres gerenciado na AWS, uma instância).
- `contexto/slack/arquitetura.md`, 2021-06-07 (migração para RDS) e 2024-02-07 (atualização do RDS).

## Notas

Data. Opções dentro da janela da decisão (primeiro registro até último commit que a implementa): 2019-04-01, `c5c258b`, primeiro commit com Postgres (adotada acima); 2019-04-02, ata do kickoff, primeiro registro escrito com o nome. O commit precede a ata em um dia. Se a regra for usar o rastro documental, a data seria 2019-04-02. O último commit de troca de versão dentro da janela é `c83bd4a` (2024-05-14).

Status e relações (propostas, não decididas). Status sugerido: Accepted, pois o Postgres segue em uso no HEAD (`docker-compose.yml`). Relações sugeridas: ADR de tenancy/schema por clínica (a ata do kickoff liga o schema por clínica ao Postgres; a ata de 2022 avalia RLS do Postgres); ADR da migração da VPS para a AWS (o RDS é Postgres, postmortem de 2022-04-12). O potential ADR sugere mesclar com a de tenancy; as fontes não sustentam nem refutam isso.
