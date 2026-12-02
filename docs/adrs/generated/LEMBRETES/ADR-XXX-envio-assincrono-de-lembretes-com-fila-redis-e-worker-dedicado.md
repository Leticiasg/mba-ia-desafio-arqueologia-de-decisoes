# ADR-XXX: Envio assíncrono de lembretes com fila Redis, worker dedicado e trava anti-duplicidade

**Status:** Proposed
**Data:** 2020-02-12

## Contexto

Em 2019-06-03 o lembrete por e-mail foi entregue como o comando `lembretes:enviar`, no cron a cada 10 minutos, enviando de forma síncrona, com uma conexão SMTP por e-mail. Rafael registrou: "por enquanto síncrono mesmo, são 3 clínicas" (Slack, `#arquitetura`). O kickoff de 2019-04-02 já previa "comando agendado no cron".

Em 2020-02-11, Marcos relatou que a Clínica Movimento reclamou de pacientes que recebiam o lembrete duas ou três vezes. O comando havia levado 14 minutos na execução das 18h do dia anterior; como o cron o chama a cada 10 minutos, a execução seguinte começava antes de a anterior terminar e as duas pegavam os mesmos agendamentos. Juliana lembrou que, quando o comando foi escrito, eram 3 clínicas e rodava em 20 segundos, e que o SMTP da VPS ficava lento à tarde.

Rafael propôs `withoutOverlapping` no schedule como paliativo. Juliana respondeu que ele resolve a duplicação, "não o tempo": a execução seguinte só pula e os lembretes atrasam. Rafael concluiu que o envio sairia de dentro do comando e que `withoutOverlapping` entraria junto.

## Opções consideradas

1. **Fila em Redis, com worker em contêiner separado** (escolhida). Marcos: "então redis. sobe um container de redis na VPS e roda o worker num container separado". Juliana: "redis eu topo, é leve".
2. **Fila com driver `database`.** Marcos: é o mais fácil, sem serviço novo, só a tabela `jobs`. Rafael não quis: o worker fica fazendo polling e lock na tabela o tempo todo, o que pesaria no Postgres, "que já fica apertado na VPS de tarde"; e havia a dúvida de em qual schema a tabela ficaria.
3. **Fila em SQS.** Juliana: "seria legal mas a gente nem tá na aws". Rafael: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".

`withoutOverlapping` isolado foi apontado como paliativo (ver Contexto) e foi mantido como complemento da fila, não como alternativa. As fontes não registram a discussão de outras alternativas, como manter o envio síncrono ou despachar na própria requisição.

## Decisão

Em 2020-02-12 10:25, Rafael fechou: "redis + worker dedicado". O comando passa a se chamar `lembretes:enfileirar` e apenas seleciona o que deve sair e despacha um job por lembrete (`EnviarLembreteAgendamento`) na fila `notificacoes`, separada da `default` porque "vai ter outras coisas lá". Um worker em contêiner próprio consome a fila.

Duas travas contra duplicidade:
- `withoutOverlapping()` no schedule do comando de enfileirar (decidido em 2020-02-11, implementado em `d79772d`).
- Um lock de cache por agendamento antes de despachar, com validade de 1 hora. Juliana pediu a trava em 2020-02-12 10:28 ("se o worker atrasar"); Marcos propôs o lock no cache por agendamento. Implementado em `8142e75`.

A fila entrou em produção em 2020-02-17 (Slack, 09:40).

## Consequências

Positivas (registradas nas fontes):
- Em 2020-02-17 o enfileirar passou a rodar em 3 segundos (Slack, Juliana, 11:20).
- Em 2020-02-18 Marcos relatou nenhuma reclamação de duplicado desde a entrada da fila.
- Os jobs ficam no Redis e podem ser reprocessados: no incidente de 2022-04-12 os jobs de lembrete "ficaram no Redis e puderam ser reprocessados" (`docs/postmortems/2022-04-12-deploy-travado.md`, "O que funcionou"; `queue:retry` na linha do tempo).

Negativas (registradas nas fontes):
- O sistema passa a depender de um serviço a mais (Redis) e de um processo worker. O Redis aparece depois em produção como ElastiCache, usado para fila e sessões (postmortem de 2022-04-12; Slack 2021-06-07 e 2021-08-10).
- A trava por lock depende de cache compartilhado; no código, o cache só passou a usar Redis em `4e96d46` (2021-08-17). Ver Needs Input.
- `docs/ARQUITETURA.md` (julho/2019) ainda descreve o fluxo síncrono, e está desatualizado desde `d79772d`.

Needs Input: o que falta saber, e nenhuma fonte responde.
- Needs Input: se o SQS foi reavaliado depois da migração para a AWS (Slack 2021-06-07 registra ElastiCache e "aplicação e worker rodando lá"); Rafael havia dito "a gente revê".
- Needs Input: se houve lembrete duplicado entre 2021-06 e 2021-08-17, quando havia duas instâncias (Slack 2021-08-10) e o cache ainda podia estar em arquivo.
- Needs Input: por que o worker inicial usou `--tries=5` (`e4cf1d5`).
- Needs Input: por que o Redis também ficou com o cache, e como o worker é executado em produção hoje (o repositório só mostra o compose).

## Evidências

Commits (conferidos com `git cat-file -e`, presentes na `main`):
- `2187466` (2019-06-04): versão síncrona, lembrete por e-mail.
- `e4cf1d5` (2020-02-12): Redis e worker no docker-compose; inclui `scripts/supervisor/horalis-worker.conf`.
- `2fb26b9` (2020-02-13): job de envio do lembrete.
- `d79772d` (2020-02-17): `lembretes:enviar` vira `lembretes:enfileirar`, com `withoutOverlapping`.
- `6252025` (2020-02-19): tabela de failed jobs.
- `8142e75` (2020-02-27): evita lembrete duplicado na fila.
- `cad4e26` (2021-06-08): remove o script de deploy da VPS (e a conf do supervisor).
- `4e96d46` (2021-08-17): sessões no Redis (muda também `config/cache.php`).

Arquivos (existentes no HEAD):
- `app/Jobs/EnviarLembreteAgendamento.php`
- `app/Console/Commands/EnfileirarLembretes.php`
- `app/Console/Kernel.php`
- `config/queue.php`
- `docker-compose.yml` (serviços `redis` e `worker`)

Arquivo existente só em commit da `main`: `scripts/supervisor/horalis-worker.conf` (em `e4cf1d5`; removido em `cad4e26`).

Rastros do porquê:
- `contexto/slack/arquitetura.md`: 2019-06-03; 2020-02-11 09:14 a 09:36; 2020-02-12 10:10 a 10:29; 2020-02-17 09:40 e 11:20; 2020-02-18 09:05; 2021-06-07; 2021-08-10.
- `contexto/atas/2019-04-02-kickoff-tecnico.md` (cron).
- `docs/postmortems/2022-04-12-deploy-travado.md`.
- `docs/ARQUITETURA.md` (descreve o fluxo anterior; não é fonte do porquê).

## Notas do gerador (fora do corpo da ADR)

- **Data.** Escolhida 2020-02-12: fechamento da decisão no Slack (10:25) e commit `e4cf1d5`. Outras datas possíveis dentro da janela: 2020-02-11 (primeiro registro, discussão e decisão de tirar o envio do comando); 2020-02-17 (`d79772d` e entrada em produção); 2020-02-27 (`8142e75`, último commit da implementação).
- **Status proposto.** Accepted: a decisão está em uso desde 2020-02-17 e o HEAD mantém o worker e a fila (`docker-compose.yml`). A decisão final fica com a equipe.
- **Relações propostas (não decididas).**
  - Relacionada às ADRs de canal de lembrete: `interface-canal-lembrete-para-trocar-canais-de-envio` e `whatsapp-principal-com-fallback-sms-e-optin` (o job é o ponto onde o canal é chamado; Slack 2020-03-10 "o job não chama o Twilio direto").
  - Possível sobreposição com ADRs de infraestrutura sobre Redis/ElastiCache, `migracao-vps-para-aws` e `duas-instancias-atras-de-balanceador-e-app-stateless` (Slack 2021-06-07 e 2021-08-10). Os potenciais INFRA e HISTORICO cobrem a mesma decisão; sugere-se consolidar em uma ADR.
  - O ajuste de timeout, tries e backoff (`83763e2`, 2024-03-12) foi tratado como ajuste de job, fora desta ADR (`potential-adrs/descartados/LEMBRETES/ajuste-de-timeout-tries-e-backoff-do-job.md`).
- **Divergências entre fontes.** Nenhuma sobre o motivo. Slack descreve o worker em "container `worker`, com supervisor reiniciando se cair"; `e4cf1d5` põe o worker no compose e a conf do supervisor em `scripts/` (duas faces, desenvolvimento e VPS).
