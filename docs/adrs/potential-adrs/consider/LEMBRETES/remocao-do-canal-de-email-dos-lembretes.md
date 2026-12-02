# Potential ADR: Retirada do e-mail como canal de lembrete

**Module**: LEMBRETES (histórico em HISTORICO)
**Category**: Architecture
**Priority**: Consider (Score: ~78, estimado; motivo ausente)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: 2023-09-12, `16d93d2`: a config passa de `canal` (env) para `'canais' => ['whatsapp','sms']`; o e-mail sai da cadeia sem ser citado no anúncio do Slack.
- **Último commit que implementa**: `5b4aca3` (2023-12-05, Juliana): apaga `app/Lembretes/Canais/EmailCanal.php`.
- **Commits (conferidos, na `main`)**: `16d93d2`, `5b4aca3`. Origem do canal: `2187466` (2019-06-04), `850b301` (2020-03-10).
- **Arquivos**: `app/Lembretes/Canais/EmailCanal.php` (existe em `850b301`..`16d93d2`, removido em `5b4aca3`); `config/lembretes.php`, `app/Lembretes/FabricaDeCanais.php` (no HEAD).
- **Rastro do porquê**: nenhum. Nada em `contexto/` ou `docs/` fala da remoção.

## What Was Identified

O e-mail (o canal original de 2019) deixou de ser usado em 2023-09-12 e o código foi apagado em 2023-12-05, duas semanas antes de a autora (Juliana) deixar a empresa (Slack `geral` 2023-12-19).

## Observado no código (fato, não motivo)

Sem e-mail, paciente sem telefone ou sem canal aceito não recebe lembrete: `CanalComFallback::enviar` lança `FalhaNoEnvioDoLembrete` e o job reentra na fila até esgotar as tentativas.

## Needs Input

- Por que o e-mail foi retirado (custo, entregabilidade, baixa leitura citada em 2020, limpeza de código morto)? Nenhuma fonte.
- O que acontece com paciente sem telefone, é caso conhecido?
- Havia plano de reintroduzir e-mail como último recurso?

## 3 Es

Estrutural: fraco a moderado. Evidente: sim para quem procura o canal e não acha. Estável: sim. Sem motivo documentável, é candidato a registro de "decisão sem rastro" (ADR com status descoberto), só se alguém da época puder confirmar. Caso contrário, nota no ADR do WhatsApp basta.

## Related Potential ADRs

`must-document/LEMBRETES/whatsapp-principal-com-fallback-sms-e-optin.md`.
