# Potential ADR: Interface `CanalLembrete` para desacoplar o job do meio de envio

**Module**: LEMBRETES
**Category**: Architecture (padrão strategy)
**Priority**: Must Document (Score: ~105, estimado: escopo 15, custo de mudança 15, conhecimento 20, mais 55 por ser a estrutura central do módulo; não é Step 0)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: 2020-03-10 10:24 (`contexto/slack/arquitetura.md`, Rafael: "o job não chama o Twilio direto. cria uma interface `CanalLembrete`"). O commit é do mesmo dia.
- **Último commit que a implementa/consolida**: `16d93d2` (2023-09-12), que acrescenta `nome()` e `aceita()` à interface e introduz `FabricaDeCanais` e `CanalComFallback`.
- **Commits (conferidos, na `main`)**: `850b301` (interface + `EmailCanal`, 2020-03-10), `8aad430` (SMS, 2020-03-12), `ecca671` (config no env, 2020-03-16), `8e6ba6a` (`LogCanal` para dev, 2020-07-08), `4c4d6a8` (testes dos canais, 2020-05-06), `16d93d2`.
- **Arquivos (existem no HEAD)**: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/Canais/LogCanal.php`, `app/Providers/AppServiceProvider.php`, `app/Jobs/EnviarLembreteAgendamento.php`.
- **Rastro do porquê**: Slack `arquitetura` 2020-03-10; Slack `geral` 2023-09-12 (retrospectiva).

## What Was Identified

O job `EnviarLembreteAgendamento` recebe um `CanalLembrete` por injeção (`handle(CanalLembrete $canal)`) e não conhece e-mail, SMS ou WhatsApp. Cada meio é uma implementação; o container resolve a implementação em `AppServiceProvider` (hoje via `FabricaDeCanais`). Em dev e testes, `LogCanal` envolve o canal real quando o `driver` da config é `log`.

## Por quê (segundo as fontes)

- Rafael (2020-03-10): o e-mail passaria a ser "só uma implementação"; "o SMS é outra implementação. quando vier whatsapp é só mais uma". Helena (2020-03-10): "um dia vai ter WhatsApp, deixa preparado".
- Retrospectiva em 2023-09-12 (Marcos: o WhatsApp "entrou como mais uma implementação... quase não mexemos no job"; Juliana: "a interface de 2020 se pagou"). Mensagem de chat, de memória.

## Alternativas

Nenhuma citada. O job chamando o provedor direto aparece só como o que se queria evitar.

## Consequências

- O WhatsApp (2023) entrou sem reescrever o job (`174d1ba`, `16d93d2`), segundo Slack e git (o job não aparece entre os arquivos de `174d1ba`).
- A assinatura mudou: a discussão previa só `enviar($paciente, $mensagem)`; o HEAD tem também `nome()` e `aceita(Paciente)`, adicionados em `16d93d2` para a cadeia de fallback.

## Needs Input

- A escolha do canal ficou "um canal pra todo mundo, configurado no .env" ("por enquanto simples", Rafael 2020-03-10). Hoje a lista é fixa em `config/lembretes.php` (`'canais' => ['whatsapp','sms']`, sem env). Nenhuma fonte diz se escolha por clínica foi considerada de novo. Falta saber se continua sendo intencional.

## 3 Es

Estrutural: sim. Evidente: sim (quem chega depois pergunta por que há uma fábrica e uma interface). Estável: sim, 2020 a 2025. É matéria de ADR.

## Related Potential ADRs

`envio-assincrono-de-lembretes-com-fila-redis.md`, `canal-sms-via-twilio.md`, `whatsapp-principal-com-fallback-sms-e-optin.md`.
