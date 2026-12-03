---
status: Accepted
date: 2019-04-01
---

# ADR-001: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01

## Contexto

O projeto nasceu em 2019-04-01 já com PostgreSQL. No commit inicial (`c5c258b`), o `docker-compose.yml` traz a imagem `postgres:11` e o `.env.example` traz `DB_CONNECTION=pgsql`.

No dia seguinte, a ata do kickoff técnico cita o banco só na lista de pontos de stack: "Banco: Postgres (o Rafael já deixou configurado)". A ata não diz por que Postgres e não cita nenhuma outra opção. A mesma ata deixa o banco e o isolamento por clínica sob a responsabilidade do Rafael Lima.

## Opções consideradas

1. PostgreSQL.
2. Needs Input: quais outros bancos foram considerados, se algum foi. Nenhuma fonte cita alternativa.

## Decisão

Usar PostgreSQL como banco da aplicação, no desenvolvimento e em produção.

Needs Input: o motivo da escolha. A frase da ata descreve o estado do ambiente ("já deixou configurado"), não o porquê.

## Consequências

### Positivas

- O isolamento de 2019, com um schema por clínica e troca do `search_path` a cada requisição, se apoia em recurso do Postgres ([ADR-003](ADR-003-um-schema-por-clinica.md); `docs/ARQUITETURA.md`).
- O desenvolvimento roda o mesmo motor da produção. Em 2022, a produção usava PostgreSQL gerenciado na AWS (RDS), segundo o postmortem de 2022-04-12.

### Negativas

- O isolamento de 2019 usava o `search_path`, recurso do Postgres. Em 2022, a ata de tenancy avaliou o Row Level Security do próprio Postgres e o descartou pelo conflito com o pool de conexões e pela falta de domínio do time.
- Needs Input: a versão do RDS em produção e a política de atualização. O compose segue as trocas de versão (`ea99585`, `3962b4f`, `c83bd4a`), mas o Slack de 2024-02-07 registra uma atualização do RDS sem dizer a versão.

## Evidências

- Commits: `c5c258b` (2019-04-01, compose com `postgres:11` e `DB_CONNECTION=pgsql`), `ea99585` (Postgres 13), `3962b4f` (Postgres 15), `c83bd4a` (Postgres 16), `989d7cc` (tag fixa `postgres:16.15-alpine`).
- Arquivos: `docker-compose.yml`, `.env.example`, `config/database.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2); `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção c); `docs/postmortems/2022-04-12-deploy-travado.md` (contexto da infraestrutura); `contexto/slack/arquitetura.md` (2021-06-07 e 2024-02-07).
- A data é a do commit `c5c258b`, o primeiro registro. A ata de 2019-04-02 vem depois e só confirma o que já estava configurado.
