# Potential ADR: Migrar a produção da VPS única para AWS (RDS, ElastiCache, aplicação e worker)

**Module**: HISTORICO
**Category**: Infrastructure
**Priority**: Must Document (Score: 120). Atenção: evidência do porquê é quase inexistente.
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: não há discussão nas fontes. Primeiro rastro de preparação: `69b2887` (2021-05-11, configuração para rodar atrás do load balancer, `TrustProxies` com `*` e log em stderr).
- **Contexto anterior (não é a decisão)**: Slack 2020-02-12, Rafael: "não vou abrir conta na aws só pra ter fila... se um dia a gente for pra lá a gente revê".
- **Conclusão**: Slack 2021-06-07 informa que a migração terminou na sexta anterior (2021-06-04), com RDS, ElastiCache, aplicação e worker na AWS, e VPS desligando em 30/06.
- **Último commit que implementa**: `cad4e26` (2021-06-08, remove script de deploy da VPS, `scripts/deploy.sh`, `scripts/crontab`, supervisor). Complementos: `d93c79b` (2021-06-15, scheduler em contêiner próprio), `3f8c39d` (2021-06-22, health check).

## What Was Identified

Produção saiu de uma VPS única (nginx, PHP-FPM, Postgres e cron juntos, backup diário do provedor, deploy por `scripts/deploy.sh`, worker com supervisor) para AWS: Postgres no RDS, Redis no ElastiCache, aplicação e worker em contêineres, atrás de balanceador (segunda instância em 2021-08-09). O postmortem de 2022 (`docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura") confirma esse desenho.

## Motivo

**Needs Input.** Nenhuma fonte diz por que a migração foi feita, quem decidiu, quando foi decidida, se houve alternativa (outro provedor, outra VPS maior) ou custo. O commit `cad4e26` não cita motivo. O Slack só registra o fato de a migração ter terminado.

Contexto citado em outros assuntos, que não é motivo registrado: o Postgres "já fica apertado na VPS de tarde" (Rafael, 2020-02-12) e disco da VPS a 85% (Marcos, 2020-05-06). Não usar como motivo sem confirmação.

## Divergência entre fontes

`docs/ARQUITETURA.md` (julho de 2019, nunca atualizado depois) descreve VPS, cron na máquina e Mailhog em dev. O postmortem de 2022 e o Slack de 2021 descrevem AWS. O documento está desatualizado, não é conflito de motivo.

## Consequências registradas

- Habilitou segunda instância e balanceador, e com isso os problemas de disco local e sessão (ver `anexos-no-s3-e-sessao-no-redis-no-lugar-de-disco-local.md`).
- O limite de conexões do RDS aparece como preocupação em 2022 (ata de 2022-05-20).

## Needs Input

- Motivo, data da decisão, responsável e alternativas.
- Custo antes e depois.
- Região e desenho de rede/backup (nada nas fontes além dos nomes dos serviços).

## 3 Es e score

Estrutural, evidente e estável. Mas sem rastro do porquê: o ADR só seria possível se alguém que viveu a época (Rafael Lima saiu em 2024-06; Thiago Fonseca entrou em 2021-06-07, depois da migração) responder. Categoria 1 do Step 0: 75 + escopo 20 + custo 10 + conhecimento 15 = 120. Se a infraestrutura vigente já tem ADR em outro módulo, tratar este como o registro da transição.

## Evidence Found in Codebase

- `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` (existem em `cad4e26^`; `48fa4b5` os introduziu em 2019-06-25).
- `docker-compose.yml`, `app/Http/Middleware/TrustProxies.php` (HEAD).

## Related Potential ADRs
- `fila-redis-no-lugar-do-envio-sincrono-de-lembretes.md`
- `anexos-no-s3-e-sessao-no-redis-no-lugar-de-disco-local.md`
