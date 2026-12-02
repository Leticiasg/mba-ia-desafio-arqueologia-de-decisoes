# Potential ADR: WhatsApp como canal principal, SMS como fallback, com opt-in por paciente

**Module**: LEMBRETES
**Category**: Architecture / Product-critical integration
**Priority**: Must Document (Score: ~110, estimado; infraestrutura de domínio crítica ao produto, base 70-75)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: pedido em 2020-03-10 (Helena, "um dia vai ter WhatsApp"; Slack 2023-09-12: "eu peço isso desde 2020"). A decisão de adotar tem como primeiro registro o piloto de julho/agosto de 2023 (citado só em Slack `geral` 2023-09-12; sem commit ou discussão da época).
- **Anúncio**: 2023-09-12 10:00 (Slack `geral`).
- **Último commit que implementa**: `16d93d2` (2023-09-12 16:00). Teste: `0e38e8f` (2023-09-19).
- **Commits (conferidos, na `main`)**: `174d1ba` (canal WhatsApp, 2023-09-05), `e1dc55f` (opt-in `aceita_whatsapp`, 2023-09-06), `16d93d2`, `0e38e8f`.
- **Arquivos (existem no HEAD)**: `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/FalhaNoEnvioDoLembrete.php`, `app/Lembretes/Canais/WhatsAppCloud.php`, `config/lembretes.php`, `app/Models/Paciente.php`, `database/migrations/*add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`, `tests/Feature/Lembretes/EnviarLembreteTest.php`.
- **Rastro do porquê**: `contexto/slack/geral.md`, 2023-09-12 10:00 a 10:32.

## What Was Identified

O WhatsApp passou a ser o primeiro canal da cadeia `['whatsapp','sms']`. `CanalComFallback` percorre os canais, pula os que não "aceitam" o paciente (WhatsApp só se `aceita_whatsapp` e há telefone), tenta o seguinte quando um canal lança exceção e, se todos falham, lança `FalhaNoEnvioDoLembrete` (o job então reentra na fila). O aceite fica no cadastro do paciente no painel; no app "entra na próxima versão" (Beatriz).

## Por quê (segundo as fontes)

- Rafael (2023-09-12): no piloto (40 clínicas, julho e agosto) as faltas caíram de 18% para 11%; o SMS "é caro por mensagem e paciente lê muito menos que whatsapp".
- Contexto de 2020 (Slack `arquitetura` 2020-03-10): clínicas já pediam WhatsApp; na época foi adiado por ser "bem burocrático" (Juliana).
- Por que não ficar só no SMS ("já que funcionava", Thiago): respondido por Rafael com os números acima.

## Alternativas

- Ficar só no SMS: rejeitada pelos motivos acima.
- Regras do fallback (WhatsApp falhou, então SMS; sem aceite, então SMS): descritas por Rafael, sem outras opções citadas.

## Consequências

- Registradas: "quase não mexemos no job" (Marcos). Divulgação dos números aos clientes liberada com a ressalva "nas clínicas do piloto" (Rafael).
- Observado no código: paciente sem telefone não é aceito por nenhum canal; nesse caso `CanalComFallback::enviar` lança `FalhaNoEnvioDoLembrete`. Não há fonte dizendo se isso é intencional (ver Needs Input).

## Needs Input

- **Por que o aceite (opt-in) é por paciente?** As fontes dizem o que ele faz, não por que (política da Meta, LGPD, pedido de clínica?). Falta saber quem exigiu e por quê.
- **Piloto sem rastro no git**: o piloto é de julho/agosto de 2023, mas o primeiro commit do canal é de 2023-09-05 (`174d1ba`) e não há outro registro de WhatsApp em nenhum branch consultado (`git log --all`). Falta saber onde o código do piloto rodou (outro repositório, branch removido, ferramenta externa?) e como o piloto escolhia as 40 clínicas.
- **"O SMS é o 18% do piloto"** (frase de Rafael) é ambígua: o 18% parece ser a taxa de faltas antes do piloto, com SMS. A fonte não mostra a base de cálculo nem se há grupo de controle. Mensagem de chat, tratar o número como declaração.
- Sem rastro de custo comparado SMS x WhatsApp, só a afirmação "é caro".
- Pacientes sem telefone e a ausência do e-mail como último recurso: ver `consider/LEMBRETES/remocao-do-canal-de-email-dos-lembretes.md`.

## Divergências entre fontes

- Cronologia: o anúncio é de 10:00 de 2023-09-12 e o commit que liga a cadeia (`16d93d2`) é de 16:00 do mesmo dia. Pode ser só o commit tardio de algo já em produção. Não resolvido.
- `docs/ARQUITETURA.md` diz que pacientes só recebem e-mail. Desatualizado.

## 3 Es

Estrutural: sim. Evidente: sim (há números e dúvida de quem chegou depois). Estável: sim, desde 2023-09. É matéria de ADR.

## Related Potential ADRs

`whatsapp-via-cloud-api-direta-da-meta-sem-bsp.md`, `interface-canal-lembrete-para-trocar-canais-de-envio.md`, `consider/LEMBRETES/canal-sms-via-twilio.md`.
