# Potential ADR: Ambiente de desenvolvimento reproduzível com Docker Compose

**Module**: INFRA
**Category**: Infraestrutura / ferramental de dev
**Priority**: Consider (Score: 80)
**Date Identified**: 2026-12-01

**Janela da decisão**: 2019-04-01 (`c5c258b`, compose e `docker/Dockerfile` no primeiro commit) até 2025-11-18 (`989d7cc`, tags fixas das imagens). Marcos: `e4cf1d5` (2020-02-12, redis e worker), `d93c79b` (2021-06-15, scheduler), `72295a3` (2021-08-10, S3 local), `eff7ee9` (2025-03-11, entrypoint espera o banco e roda migrate/seed).

---

## What Was Identified
O compose define nginx, app (php-fpm), worker, scheduler, postgres, redis e `adobe/s3mock`. Desde o primeiro commit o ambiente local é em contêineres; a aplicação em si foi construída em torno dele. Ele não é a produção (que roda na AWS), e é isso que um agente novo precisa saber, porque `docs/ARQUITETURA.md` ainda mistura os dois (cita mailhog e `deploy.sh`).

A evolução é toda manutenção: Postgres 11→13→15→16 (`ea99585`, `3962b4f`, `c83bd4a`), troca de MinIO por s3mock (`23ac85a`), mailhog removido (`9ca4b39`), gzip no nginx (`239b90b`), banco de teste (`5bedfc9`), tags fixas (`989d7cc`). Sem discussão nos rastros.

## Why This Might Deserve an ADR / Veredito
- Parte "compose como ambiente oficial de dev": candidata fraca a ADR, porque não há motivo registrado e o custo de mudar é baixo. A parte que merece registro é a **paridade dev/produção** (as peças existem em dev para espelhar fila, sessão e S3 da produção), mas isso é inferência, não consta nas fontes.
- Parte "trocas de versão, mailhog, MinIO→s3mock, gzip, tags": **não é matéria de ADR** (manutenção/ajuste local, 3 Es falham em "estrutural").
- 3 Es do conjunto: estrutural parcial, evidente sim, estável sim. Recomendação: registrar como ADR curta de "ambiente local" apenas se o time quiser fixar a regra "dev ≠ prod".

## Evidence Found in Codebase
- [`docker-compose.yml`](../../../../../docker-compose.yml), [`docker/Dockerfile`](../../../../../docker/Dockerfile), [`docker/entrypoint.sh`](../../../../../docker/entrypoint.sh), [`docker/nginx/default.conf`](../../../../../docker/nginx/default.conf), [`docker/postgres/criar-banco-testes.sql`](../../../../../docker/postgres/criar-banco-testes.sql), [`.env.example`](../../../../../.env.example), [`README.md`](../../../../../README.md) (seção de execução).
- Commits conferidos na `main`: `c5c258b`, `e4cf1d5`, `d93c79b`, `72295a3`, `23ac85a`, `9ca4b39`, `eff7ee9`, `239b90b`, `5bedfc9`, `989d7cc`, `dedbf7d` (2021-02-09, README do ambiente local).
- Rastros: `contexto/slack/arquitetura.md` 2025-03-11 15:00 (Thiago: compose "espera o postgres e roda migrate e seed sozinho na primeira subida"); 2021-08-10 11:12 (Thiago: "minio no compose de dev").

### Divergências
- `docs/ARQUITETURA.md` (2019): dev = app, nginx, postgres e mailhog; HEAD: sem mailhog, com worker, scheduler, redis, s3mock. Mailhog removido em `9ca4b39` (2024-06-11) sem motivo registrado.
- Mapping (INFRA) cita "redis 7.2" e "postgres 16": confere com o compose do HEAD (`redis:7.2.16-alpine`, `postgres:16.15-alpine`).

## Questions to Address in ADR (if created)
- Needs Input: por que contêineres desde o dia 1 (o kickoff diz que a hospedagem era uma VPS e não menciona Docker)?
- Needs Input: por que o `scheduler` ganhou contêiner (`d93c79b`, 2021-06-15) e o que mudou em produção para agendar tarefas (a VPS usava cron, `scripts/crontab`)? Não há fonte.

## Related Potential ADRs
`migracao-vps-para-aws.md`, `redis-como-fila-e-worker-dedicado.md`.
