# Potential ADR: Redis como infraestrutura de fila, com worker em processo dedicado

**Module**: INFRA (sobreposição com LEMBRETES)
**Category**: Infraestrutura / processamento assíncrono
**Priority**: Must Document (Score: 140)
**Date Identified**: 2026-12-01

**Janela da decisão**: 2020-02-11 (Slack: reclamação de lembretes duplicados, primeiro registro) até 2020-02-17 (`d79772d`, remove o comando síncrono; fila no ar às 09:40). Commits: `e4cf1d5` (2020-02-12), `2fb26b9` (2020-02-13), `d79772d` (2020-02-17).

---

## Existing ADR Context
Sobreposição já existente com `../LEMBRETES/envio-assincrono-de-lembretes-com-fila-redis.md` (módulo LEMBRETES). Este arquivo cobre só a escolha da infraestrutura (Redis em vez de `database`/SQS, worker em contêiner à parte). Se o time consolidar, manter uma única ADR.

## What Was Identified

O envio de lembretes era síncrono, no comando `lembretes:enviar` a cada 10 min. Em 2020-02-10 o comando levou 14 min, execuções se sobrepuseram e pacientes receberam 2 ou 3 lembretes. A resposta foi tirar o envio do comando e despachar um job por lembrete numa fila. Três drivers foram comparados: `database`, Redis e SQS. Foi escolhido Redis, com worker num contêiner separado (`worker`), na fila `notificacoes`. O Redis passou depois a servir também cache (lock por agendamento, citado no Slack) e sessão (2021-08).

## Why This Might Deserve an ADR
- **Impact**: Redis virou dependência obrigatória (fila, cache, sessão); sem ele o sistema não sobe (`docker-compose.yml`: `app` depende de `redis`).
- **Trade-offs**: ver motivos abaixo, documentados com fonte.
- **Future Implications**: em 2022 o Redis gerenciado (ElastiCache) é a fila; o postmortem mostra que os jobs "ficaram no Redis e puderam ser reprocessados".
- **Temporal Context**: estável desde 2020-02 (6 anos 9 meses). O worker permanece em `docker-compose.yml`.

3 Es: passa.

## Evidence Found in Codebase

### Key Files
- [`docker-compose.yml`](../../../../../docker-compose.yml) - serviços `redis` (`redis:7.2.16-alpine`) e `worker` (`queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`)
- [`config/queue.php`](../../../../../config/queue.php), [`.env.example`](../../../../../.env.example) (`QUEUE_CONNECTION=redis`)
- `scripts/supervisor/horalis-worker.conf` em `e4cf1d5` (worker na VPS via supervisor, removido em `cad4e26`)

### Commits (conferidos, na `main`)
`e4cf1d5`, `2fb26b9`, `d79772d`, `83763e2` (2024-03-12, timeout/tries/backoff dos jobs), `3962b4f` (2023-04-11, Redis 7).

### Rastros e motivos (fonte: `contexto/slack/arquitetura.md`)
- 2020-02-11 09:14-09:36: causa da duplicação e proposta de fila; `withoutOverlapping` considerado paliativo, que "resolve a duplicação, não o tempo".
- 2020-02-12 10:10-10:29: `database` descartado por Rafael porque o worker "fica fazendo polling e lock na tabela jobs o tempo todo, isso pesaria no Postgres, que já fica apertado na VPS de tarde" e pela dúvida de em qual schema a tabela ficaria; SQS descartado porque "a gente nem tá na aws... se um dia a gente for pra lá a gente revê"; Redis aceito por ser "leve". Decisão: "redis + worker dedicado".
- 2020-02-17 09:40 e 11:20: no ar; `enfileirar` roda em 3 s.

### Divergências
- Slack (2020-02-17) fala em worker "com supervisor reiniciando se cair" num "container `worker`"; `e4cf1d5` põe o worker no compose de dev e a conf do supervisor em `scripts/` para a VPS. Não é contradição, só duas faces (dev e VPS); registrar para não confundir.
- A revisão "se um dia for pra AWS a gente revê" se cumpriu em 2021 sem reabrir a escolha: em produção o Redis é ElastiCache, SQS não foi adotado. Motivo de manter Redis na AWS em vez de SQS: Needs Input.

### Impact Analysis
- Introduced: 2020-02-12. Modified: Redis 7 (2023), tries/timeout (2024-03-12, após incidente de Twilio, que é ajuste de job, não decisão).
- Não é matéria de ADR: o ajuste `83763e2` (timeout 30, tries 3, backoff) é correção pós-incidente, vai na ADR de lembretes se for o caso.

## Alternativas (documentadas)
`withoutOverlapping` (paliativo), driver `database`, SQS. Descartadas pelos motivos acima.

## Questions to Address in ADR (if created)
- Needs Input: por que o Redis também ficou com cache e sessão (a sessão tem motivo em 2021-08-10, o cache não)?
- Needs Input: como o worker é executado em produção hoje (o repo só mostra o compose).

## Related Potential ADRs
- `migracao-vps-para-aws.md`, `duas-instancias-atras-de-balanceador-e-app-stateless.md`; LEMBRETES e ANEXOS em outros módulos.
