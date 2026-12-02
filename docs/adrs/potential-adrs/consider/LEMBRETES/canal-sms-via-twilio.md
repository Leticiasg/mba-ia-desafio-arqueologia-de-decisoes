# Potential ADR: Adicionar SMS via Twilio em vez de continuar só com e-mail

**Module**: LEMBRETES
**Category**: Technology / Integração externa
**Priority**: Consider (Score: ~90, estimado)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: 2020-03-10 10:02 (`contexto/slack/arquitetura.md`, Helena: clínicas dizem que "paciente não lê e-mail").
- **Último commit que implementa**: `ecca671` (2020-03-16, config no env); produção em 2020-03-16 11:45 (Slack).
- **Commits (conferidos, na `main`)**: `8aad430` (canal SMS Twilio, 2020-03-12), `ecca671`. Correções posteriores de telefone, não da decisão: `13eb367` (2020-09-09).
- **Arquivos (existem no HEAD)**: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php` (`sms.*`), `app/Lembretes/Telefone.php`.
- **Rastro do porquê**: Slack `arquitetura` 2020-03-10.

## What Was Identified

Rollout inicial só em 3 clínicas, depois no resto. O SMS é feito por HTTP direto na API REST do Twilio (`Http::asForm()`), sem SDK. Hoje continua vivo como fallback do WhatsApp.

## Por quê (segundo as fontes)

- Helena: 6 clínicas ouvidas na semana, todas dizem que o paciente não lê e-mail; a Odonto Vila Mariana mediu faltas de 22% em fevereiro/2020 (dado de segunda mão, citado por Helena).
- Rafael: ficar só no e-mail não resolve; provedor externo ("não vou inventar nada"); Twilio por "API simples e tem número brasileiro".

## Alternativas

- Manter e-mail e melhorar texto/horário, com aviso 24 h e 2 h antes (Marcos): Helena respondeu que não é questão de horário; Rafael concordou.
- WhatsApp oficial: adiado por ser "bem burocrático" (Juliana). Retomado em 2023 (outro potential ADR).
- Outros provedores de SMS: não citados. Needs Input: houve comparação além do Twilio?

## Needs Input

- Custo por SMS: Marcos disse "uns centavos, te mando a planilha"; a planilha não está nas fontes.
- Efeito medido do SMS sobre as faltas entre 2020 e 2023: nenhuma fonte.

## 3 Es

Estrutural: moderado (integração externa). Evidente: sim. Estável: sim (2020-2025), mas hoje é subordinado à decisão do WhatsApp, que descreve a cadeia atual. Por isso "consider": pode virar uma seção do ADR do WhatsApp ou ficar separado por ser o único fornecedor de SMS.

## Related Potential ADRs

`must-document/LEMBRETES/interface-canal-lembrete-para-trocar-canais-de-envio.md`, `must-document/LEMBRETES/whatsapp-principal-com-fallback-sms-e-optin.md`.
