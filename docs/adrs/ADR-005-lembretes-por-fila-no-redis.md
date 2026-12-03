---
status: Accepted
date: 2020-02-12
---

# ADR-005: Lembretes enviados por fila no Redis, com worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12

## Contexto

O lembrete por e-mail entrou em 2019-06-04 (`2187466`). Era o comando `lembretes:enviar`, chamado pelo cron a cada 10 minutos, que mandava os e-mails na hora, um por conexão SMTP. No Slack, Rafael comentou: "por enquanto síncrono mesmo, são 3 clínicas".

Em 2020-02-11, Marcos contou que a Clínica Movimento reclamava de pacientes recebendo o lembrete duas ou três vezes. Na véspera, o comando tinha levado 14 minutos. Como o cron chama a cada 10, a execução seguinte começava antes de a anterior acabar, e as duas pegavam os mesmos agendamentos. Juliana lembrou que o comando rodava em 20 segundos quando foi escrito, com três clínicas, e que o SMTP da VPS ficava lento à tarde.

Rafael sugeriu `withoutOverlapping` como paliativo. Juliana respondeu que isso resolvia a duplicação, mas não o tempo: a execução seguinte só pularia, e os lembretes atrasariam. Ficou combinado tirar o envio de dentro do comando, mantendo o `withoutOverlapping`.

## Opções consideradas

1. **Fila no Redis, com o worker num contêiner separado.** Proposta do Marcos. Juliana concordou: "redis eu topo, é leve".
2. **Fila com o driver `database`.** Era a mais simples, porque não exigia serviço novo, só a tabela `jobs`. Rafael não quis: o worker faria polling e lock na tabela o tempo todo, pesando num Postgres "que já fica apertado na VPS de tarde". Também havia a dúvida de em qual schema a tabela ficaria ([ADR-003](ADR-003-um-schema-por-clinica.md)).
3. **SQS.** Descartado porque o sistema não estava na AWS. Rafael disse: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".

## Decisão

Em 2020-02-12, Rafael fechou: "redis + worker dedicado". A partir daí:

- o comando vira `lembretes:enfileirar`, que só seleciona o que precisa sair e despacha um job `EnviarLembreteAgendamento` por lembrete;
- os jobs vão para a fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá";
- um worker separado consome a fila. As fontes divergem sobre a forma: o Slack de 2020-02-17 fala em "container `worker`, com supervisor", e `e4cf1d5` traz o contêiner no compose e também um arquivo do supervisor que roda o worker direto na VPS. Needs Input: qual dos dois rodou em produção.

Duas travas evitam lembrete repetido. Uma é o `withoutOverlapping()` no agendamento do comando (`d79772d`). A outra, pedida pela Juliana "se o worker atrasar", é um lock no cache por agendamento, válido por uma hora, antes de despachar (`8142e75`).

A fila entrou em produção em 2020-02-17. Marcos avisou às 09h40, e o commit `d79772d` é das 16h10 do mesmo dia. As fontes não explicam a ordem.

## Consequências

### Positivas

- O comando de enfileirar passou a rodar em 3 segundos (Slack, 2020-02-17).
- Não houve mais reclamação de lembrete duplicado depois da troca (Slack, 2020-02-18).
- Os jobs ficam no Redis e podem ser reprocessados. No incidente de 2022-04-12, os lembretes que falharam foram reenviados com `queue:retry` (postmortem).

### Negativas

- O sistema ganha mais um serviço (Redis) e um processo a manter (worker).
- O lock contra duplicidade depende de um cache compartilhado entre os processos. No código, o cache só passou para o Redis em `4e96d46` (2021-08-17).
- Needs Input: se o SQS foi reconsiderado depois da ida para a AWS em 2021, como o Rafael tinha sugerido.
- Needs Input: por que o worker começou com `--tries=5` (`e4cf1d5`). O valor mudou depois, em `83763e2`.

## Evidências

- Commits:
  - `2187466` (2019-06-04, lembrete síncrono por e-mail);
  - `e4cf1d5` (2020-02-12, Redis e worker no docker-compose);
  - `2fb26b9` (2020-02-13, job de envio);
  - `d79772d` (2020-02-17, `lembretes:enviar` vira `lembretes:enfileirar`);
  - `6252025` (2020-02-19, failed jobs);
  - `8142e75` (2020-02-27, evita lembrete duplicado na fila).
- Arquivos:
  - `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php` e `docker-compose.yml`;
  - `app/Console/Commands/EnviarLembretes.php`, que existiu até `d79772d`.
- Rastros:
  - `contexto/slack/arquitetura.md` (2019-06-03; 2020-02-11; 2020-02-12; 2020-02-17; 2020-02-18);
  - `docs/postmortems/2022-04-12-deploy-travado.md`.

  As fontes não divergem sobre o motivo. O `docs/ARQUITETURA.md` ainda descreve o envio síncrono.
- A data é a da conversa que fechou a decisão e do commit `e4cf1d5`, no mesmo dia.
