# Potential ADR: PostgreSQL como banco de dados da aplicação

**Module**: INFRA (sobreposição com TENANCY)
**Category**: Tecnologia / dados
**Priority**: Must Document (Score: 135)
**Date Identified**: 2026-12-01

**Janela da decisão**: 2019-04-01 (`c5c258b`, `postgres:11` no compose do primeiro commit; um dia antes do kickoff) até 2024-05-14 (`c83bd4a`, `postgres:16` no compose, última troca de versão). Versões: `ea99585` (2022-01-18, 13), `3962b4f` (2023-04-11, 15), `c83bd4a` (16), `989d7cc` (2025-11-18, tag fixa `16.15-alpine`).

---

## What Was Identified

O banco é PostgreSQL desde o primeiro commit. O kickoff registra a escolha sem motivo: "Banco: Postgres (o Rafael já deixou configurado)". Depois, decisões estruturais passaram a depender de recursos do Postgres: schema por clínica com `search_path` (2019) e, em 2022, a unificação em schema único, na qual Row Level Security do Postgres foi avaliado e descartado. Em produção o banco é RDS (ver ADR da migração). As trocas de versão no compose são manutenção, não decisão.

## Why This Might Deserve an ADR
- **Impact**: toda a persistência; a opção por schemas só era possível por causa do Postgres.
- **Team Knowledge**: sim; dev e produção precisam concordar (o compose fixa 16.15; a versão do RDS: Needs Input).
- **Cost to Change**: alto.
- **Temporal Context**: estável desde 2019-04 (7 anos).

3 Es: estrutural sim; evidente: o motivo não está registrado; estável sim. Passa, com ressalva de que o "porquê" é lacuna.

## Evidence Found in Codebase
- [`docker-compose.yml`](../../../../../docker-compose.yml) (`postgres:16.15-alpine`), [`.env.example`](../../../../../.env.example) (`DB_CONNECTION=pgsql`), `docker/postgres/criar-banco-testes.sql`.
- `c5c258b:docker-compose.yml` (`postgres:11`), `c5c258b:.env.example`.
- Commits conferidos na `main`: `c5c258b`, `ea99585`, `3962b4f`, `c83bd4a`, `989d7cc`, `5bedfc9`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` seção 2 ("Banco: Postgres (o Rafael já deixou configurado)"); `contexto/atas/2022-05-20-reuniao-tenancy.md` (RLS do Postgres considerado e descartado, no escopo de TENANCY); postmortem (RDS, uma instância).

### Divergência de cronologia
O `c5c258b` (2019-04-01) precede a ata do kickoff (2019-04-02), que lista "criar repositório, projeto Laravel e ambiente" como próximo passo. Ou seja, a escolha já estava feita antes da reunião que a registra. O kickoff não é, portanto, o primeiro registro; é o primeiro registro escrito com o nome.

## Questions to Address in ADR (if created)
- Needs Input: por que Postgres e não MySQL (o ecossistema Laravel é majoritariamente MySQL)? Nenhuma fonte diz. "O Rafael já deixou configurado" é descrição, não motivo.
- Needs Input: versão do RDS em produção e política de upgrade.
- As trocas 11→13→15→16 no compose não são ADR (manutenção).

## Related Potential ADRs
- `migracao-vps-para-aws.md`; TENANCY (schema por clínica e `tenant_id`).

## Additional Notes
Considerar mesclar com a ADR de TENANCY se o time achar que o "motivo" do Postgres é só viabilizar schemas. Isso é suposição; não está nas fontes.
