# Não é ADR: ajuste de timeout, tries e backoff do job de lembrete

**Module**: LEMBRETES
**Veredito**: incidente + ajuste de configuração. Não registrar como ADR; incorporar como consequência/nota ao ADR da fila.

## Janela e rastros

- **Primeiro registro e fim**: 2024-03-12 (Slack `arquitetura` 09:50 a 10:01), no ar em 2024-03-13. Commit: `83763e2` (2024-03-12, conferido, na `main`).
- **Arquivos**: `app/Jobs/EnviarLembreteAgendamento.php`, `docker-compose.yml` (serviço `worker`), `config/queue.php` (`retry_after` 90).

## O que aconteceu (fontes)

Twilio instável em 2024-03-11; job com `$timeout=120` e `$tries=5` contra worker com timeout padrão de 60 s: o worker matava o job antes, que voltava à fila, às vezes depois de o SMS já ter saído (duplicidade e jobs presos). Ajuste: `$timeout=30`, `$tries=3`, `$backoff=[30,120,300]`, worker `--tries=3 --timeout=60`; Marcos lembra que `retry_after` deve ser maior que o timeout do worker (já era 90).

## 3 Es

Estrutural: não (valores de configuração, 2 arquivos). Evidente: pouco. Estável: pode mudar a cada incidente. Red Flags 3 e 5 (detalhe de configuração, parte de uma estratégia maior).

## Vale guardar

A relação "timeout do job (30) < timeout do worker (60) < `retry_after` (90)" é um invariante que quebrou uma vez. Registrar como nota no ADR da fila ou em runbook, não como decisão separada.

## Needs Input

Por que 30/3/30-120-300 e não outros valores: só se sabe a motivação (alinhar com o worker); a escolha dos números não foi justificada.
