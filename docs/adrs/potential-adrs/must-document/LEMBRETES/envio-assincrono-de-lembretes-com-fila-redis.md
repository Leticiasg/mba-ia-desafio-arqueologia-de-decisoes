# Potential ADR: Envio de lembretes assíncrono, com fila Redis, worker dedicado e trava anti-duplicidade

**Module**: LEMBRETES
**Category**: Architecture / Technology
**Priority**: Must Document (Score: ~105, estimado; Step 0 categoria 1, Redis como serviço de infraestrutura)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: 2020-02-11 (`contexto/slack/arquitetura.md`, Marcos relata lembretes duplicados). Antes disso, a versão síncrona nasce em 2019-06-03/04 (`2187466`) e é citada no kickoff de 2019-04-02 ("comando agendado no cron").
- **Fechamento da discussão**: 2020-02-12 10:25 ("fechado: redis + worker dedicado").
- **Último commit que implementa**: `8142e75` (2020-02-27, lock de cache). A fila entrou em produção em 2020-02-17 (Slack).
- **Commits (todos conferidos com `git cat-file -e` e presentes na `main`)**: `e4cf1d5` (redis e worker no compose, 2020-02-12), `2fb26b9` (job de envio, 2020-02-13), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar` + `withoutOverlapping`, 2020-02-17), `6252025` (tabela de failed jobs, 2020-02-19), `8142e75` (lock `Cache::add`, 2020-02-27). Ponto de partida síncrono: `2187466` (2019-06-04).
- **Arquivos**: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml` (serviço `worker`). Em `e4cf1d5`: `scripts/supervisor/horalis-worker.conf` (removido depois em `cad4e26`, 2021-06-08, junto com o deploy da VPS).
- **Rastro do porquê**: `contexto/slack/arquitetura.md`, 2020-02-11 a 2020-02-12 e 2020-02-17/18.

## What Was Identified

Os lembretes saíam por um comando de cron síncrono (`lembretes:enviar`, a cada 10 min), com uma conexão SMTP por e-mail. Em fevereiro de 2020 o comando passou a levar mais que o intervalo do cron, e execuções sobrepostas enviavam o mesmo lembrete duas ou três vezes. A decisão foi tirar o envio de dentro do comando: o comando só seleciona e despacha um job por agendamento (`EnviarLembreteAgendamento`) para a fila `notificacoes` em Redis, consumida por um worker em contêiner próprio. Duas travas contra duplicidade: `withoutOverlapping()` no schedule e `Cache::add("lembretes:enfileirado:{id}", ..., 1h)` antes de despachar.

## Por quê (segundo as fontes)

- Slack 2020-02-11: o comando levou 14 min (era 20 s com 3 clínicas); o cron seguinte começava antes do anterior acabar e ambos pegavam os mesmos agendamentos; o SMTP da VPS ficava lento à tarde.
- `withoutOverlapping` sozinho foi descartado como solução: "resolve a duplicação, não o tempo" (Juliana).
- Resultado relatado: 2020-02-17 "enfileirar rodando em 3 segundos"; 2020-02-18 "nenhuma reclamação de duplicado".

## Alternativas (só as citadas)

- **Driver `database`**: descartado por Rafael: o worker faria polling e lock na tabela `jobs` o tempo todo, o que pesaria no Postgres "que já fica apertado na VPS de tarde"; e havia a dúvida de em qual schema ficaria a tabela (era a época do schema por clínica).
- **SQS**: descartado porque "a gente nem tá na aws"; Rafael: "se um dia a gente for pra lá a gente revê".
- **Apenas `withoutOverlapping`**: paliativo, mantido junto com a fila.
- **Fila na própria request / sync**: não discutida.

## Consequências

- Registradas nas fontes: tempo do enfileirar caiu para ~3 s; duplicados cessaram; jobs ficam no Redis e podem ser reprocessados (`docs/postmortems/2022-04-12-deploy-travado.md`, "O que funcionou", e `queue:retry` na linha do tempo do incidente).
- Observado no código (não é motivo registrado): o job reconfere `ativo()` e `lembrete_enviado_em` antes de enviar; a conexão `redis` tem `retry_after => 90`.

## Needs Input

- Em 2021-06 a aplicação migrou para a AWS (Slack 2021-06-07, ElastiCache). Rafael tinha dito que SQS seria revisto "se um dia" fossem para lá. Não há registro de que isso foi reavaliado. O que falta saber: houve reavaliação do SQS depois da migração, ou a decisão simplesmente ficou?
- A trava `Cache::add` depende de um cache compartilhado entre instâncias. Em 2020 o `.env.example` tinha `CACHE_DRIVER=file`; passou a `redis` só em `4e96d46` (2021-08-17). Nenhuma fonte diz se isso foi considerado. Needs Input: quem sabe se houve duplicidade entre 2021-06 (duas instâncias, segundo Slack 2021-08-10) e 2021-08?

## 3 Es

Estrutural: sim (muda o fluxo de envio e acrescenta um serviço). Evidente: sim (a razão é de incidente e há alternativas explícitas). Estável: sim, em uso desde 2020-02. É matéria de ADR. O Redis como serviço compartilhado (fila, cache, sessão) provavelmente é coberto também pelos módulos INFRA/ANEXOS; este arquivo trata só da decisão de assincronia do envio.

## Divergências entre fontes

- `docs/ARQUITETURA.md` (julho/2019) descreve `lembretes:enviar` síncrono por SMTP. Está desatualizado desde 2020-02-17 (`d79772d`). Não é divergência de motivo, é documento velho.

## Related Potential ADRs

- `interface-canal-lembrete-para-trocar-canais-de-envio.md`, `whatsapp-principal-com-fallback-sms-e-optin.md`.
- Ajuste posterior de timeout/tries/backoff: ver `descartados/LEMBRETES/ajuste-de-timeout-tries-e-backoff-do-job.md`.
