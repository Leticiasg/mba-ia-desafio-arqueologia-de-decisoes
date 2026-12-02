# Potential ADR: Fila Redis com worker dedicado no lugar do envio síncrono de lembretes

**Module**: HISTORICO (o mecanismo antigo é o histórico; Redis e worker vivem no HEAD e podem aparecer em outro módulo)
**Category**: Architecture / Infrastructure
**Priority**: Must Document (Score: 125)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Origem do mecanismo antigo**: 2019-06-03 (Slack: "por enquanto síncrono mesmo, são 3 clínicas"; `2187466`, 2019-06-04, `lembretes:enviar` por e-mail).
- **Primeiro registro da decisão nova**: 2020-02-11 (Slack `#arquitetura`, reclamação de lembrete duplicado).
- **Último commit que implementa**: `d79772d` (2020-02-17, `lembretes:enviar` vira `lembretes:enfileirar`). Sequência: `e4cf1d5` (02-12, redis e worker no compose), `2fb26b9` (02-13, job `EnviarLembreteAgendamento`), `6252025` (02-19, failed jobs), `8142e75` (02-27, trava de duplicidade no cache).
- Ajuste posterior de timeout/tries/backoff: `83763e2` (2024-03-12), resposta a outro incidente; ADR própria ou nota, não parte desta.

## What Was Identified

O comando agendado a cada 10 minutos enviava e-mail dentro do próprio loop, uma conexão SMTP por mensagem, passando por todos os schemas. Passou a só selecionar o que deve sair e despachar um job por lembrete na fila `notificacoes`, num Redis, com worker em contêiner separado (supervisor reiniciando). O schedule ganhou `withoutOverlapping()` (`app/Console/Kernel.php`, no HEAD) e a trava `Cache::add` por agendamento evita despachar duas vezes.

## Motivo (de onde sai o porquê)

Slack `#arquitetura`, 2020-02-11/12 (Marcos, Juliana, Rafael). Única versão:
- Clínica Movimento recebia lembrete duplicado ou triplicado.
- O comando levou 14 min numa execução; o cron chama a cada 10 min, a execução seguinte começava antes da anterior terminar e as duas pegavam os mesmos agendamentos.
- Envio síncrono, SMTP lento à tarde na VPS. Juliana: eram 3 clínicas e rodava em 20 s quando foi escrito.
- Resultado medido: o enfileirar passou a rodar em 3 s (2020-02-17), sem reclamação de duplicado no dia seguinte.

`docs/ARQUITETURA.md` ainda descreve o fluxo síncrono (`lembretes:enviar`, e-mail na hora): desatualizado, não é fonte do porquê.

## Alternativas (Slack, 2020-02-11/12)

- `withoutOverlapping` sozinho: Juliana apontou que resolve a duplicação mas não o tempo, a execução seguinte pula e os lembretes atrasam. Entrou junto com a fila, como complemento.
- Fila com driver `database`: o mais fácil (sem serviço novo), mas Rafael não quis: polling e lock na tabela `jobs` pesariam no Postgres, "que já fica apertado na VPS de tarde", e havia dúvida sobre em qual schema a tabela ficaria.
- SQS: Juliana e Rafael descartaram porque a empresa não estava na AWS; Rafael: "se um dia a gente for pra lá a gente revê".
- Redis: escolhido, "leve" (Juliana).

## Consequências

- Duplicidade resolvida no dia seguinte (Slack 2020-02-18).
- Em 2021 a empresa foi para a AWS (ver `migracao-da-vps-para-aws.md`) e o postmortem de 2022 descreve Redis gerenciado (ElastiCache) para fila e sessões. Needs Input: não há registro de que a revisão de SQS prometida em 2020-02-12 tenha sido feita.
- A fila abriu espaço para o canal de lembrete evoluir (SMS, WhatsApp), mas essa ligação não é afirmada nas fontes.
- O worker no compose mantém `--queue=notificacoes,default` no HEAD.

## Needs Input

- Por que `tries=5` no worker inicial (`e4cf1d5`): nada nas fontes.
- Se SQS foi reavaliado depois da ida para AWS.

## 3 Es e score

Estrutural, evidente, estável (6+ anos). Categoria 1 do Step 0 (infraestrutura: Redis), base 75 + escopo 20 + custo 15 + conhecimento 15 = 125. Pode haver ADR equivalente em outro módulo (Redis/filas); revisar duplicidade ao montar o índice.

## Evidence Found in Codebase

- `app/Console/Commands/EnviarLembretes.php` (existe em `d79772d^`), `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml` (HEAD).
- `scripts/supervisor/horalis-worker.conf` (existe em `cad4e26^`).

Trecho (`8142e75`, trava de duplicidade):
```php
if (Cache::add("lembretes:enfileirado:{$tenant->id}:{$id}", true, now()->addHour())) {
    EnviarLembreteAgendamento::dispatch($tenant->id, $id);
```

## Related Potential ADRs
- `migracao-da-vps-para-aws.md`
