# Potential ADR: Integração direta com a WhatsApp Cloud API da Meta, sem BSP

**Module**: LEMBRETES
**Category**: Technology / Integração externa
**Priority**: Must Document (Score: ~100, estimado; fornecedor crítico com dados de paciente trafegando)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: `174d1ba` (2023-09-05), commit do canal. A discussão sobre BSP aparece só depois, em retrospectiva, em `contexto/slack/geral.md` 2023-09-12 10:20 a 10:25 (resposta a Thiago, que "chegou depois").
- **Último commit que implementa**: `174d1ba` (a config do canal em `config/lembretes.php` foi tocada depois só em `16d93d2`, 2023-09-12).
- **Commits (conferidos, na `main`)**: `174d1ba`, `16d93d2`.
- **Arquivos (existem no HEAD)**: `app/Lembretes/Canais/WhatsAppCloud.php`, `config/lembretes.php` (`whatsapp.versao_api`, `token`, `phone_number_id`, `template`), `app/Lembretes/Telefone.php`.
- **Rastro do porquê**: Slack `geral` 2023-09-12.

## What Was Identified

O canal chama `https://graph.facebook.com/{versao}/{phone_number_id}/messages` por HTTP, com token do app e uma mensagem de *template* (`lembrete_consulta`, `pt_BR`) cujo corpo recebe o texto montado pelo job. Não há intermediário (BSP).

## Por quê (segundo as fontes)

- Juliana: "olhamos dois BSPs"; cobram por mensagem "em cima do que a meta já cobra" e seria "mais um intermediário guardando dado de paciente".
- Rafael: a Cloud API direta "ficou simples": template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.

## Alternativas

BSP (dois avaliados, sem nome nas fontes). Comparação de preços: Needs Input.

## Consequências

Nenhuma registrada além da simplicidade citada. Observado no código: a versão da API vem do env (`WHATSAPP_API_VERSION`, padrão `v18.0`) e o texto inteiro do lembrete vai como único parâmetro do template.

## Needs Input

- Quais BSPs, que preços, e quem decidiu (a decisão aparece no código antes da conversa).
- Quem cuida da aprovação do template na Meta e da renovação do token/versão da API: nenhuma fonte diz. Nenhum commit atualiza `v18.0` desde 2023-09.
- Tratamento de dados do paciente com a Meta (LGPD): a fonte só cita "intermediário guardando dado", não analisa a Meta como operadora.

## 3 Es

Estrutural: sim (dependência externa de produção). Evidente: sim, a pergunta "por que não BSP?" já foi feita. Estável: sim. Matéria de ADR, mas com muitas lacunas; o ADR formal deve nascer com a seção "Needs Input" preenchida por quem estava na época.

## Related Potential ADRs

`whatsapp-principal-com-fallback-sms-e-optin.md`.
