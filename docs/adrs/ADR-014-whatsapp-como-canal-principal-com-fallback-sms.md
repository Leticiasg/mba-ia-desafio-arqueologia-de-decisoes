---
status: Accepted
date: 2023-09-12
amends: ADR-006
---

# ADR-014: WhatsApp como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:** amends [ADR-006](ADR-006-sms-pelo-twilio-atras-da-interface-de-canal.md)

## Contexto

Desde 2020, os lembretes saíam por um único canal para todos os pacientes, escolhido no `.env` ([ADR-006](ADR-006-sms-pelo-twilio-atras-da-interface-de-canal.md)). O padrão do código era o SMS (`ecca671`), e o anúncio de 2023 diz "sai SMS como antes". Já em 2020, as clínicas pediam WhatsApp. O pedido ficou para depois porque, segundo Juliana, o canal oficial era "bem burocrático".

Em 2023-09-12, Rafael anunciou no #geral os números de um piloto com 40 clínicas, em julho e agosto: as faltas caíram de 18% para 11%.

Needs Input: onde e como o piloto rodou. Não há commit de WhatsApp antes de `174d1ba` (2023-09-05).

## Opções consideradas

1. **WhatsApp como canal principal, com SMS como reserva, só para pacientes que aceitaram.**
2. **Ficar só no SMS.** Thiago perguntou por que não, "já que funcionava". Rafael respondeu: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp".

Needs Input: se outras regras de fallback ou de consentimento foram discutidas. As fontes não registram.

## Decisão

Rafael anunciou: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback". E completou: "o whatsapp só vai pra paciente com `aceita_whatsapp` marcado. sem aceite, ou se a mensagem falhar, sai SMS como antes".

Marcos explicou a implementação: o WhatsApp "entrou como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms". Isso mudou a decisão de 2020 em dois pontos:

- o canal único escolhido no `.env` deu lugar a uma lista em ordem de preferência, `['whatsapp', 'sms']` em `config/lembretes.php`;
- a interface ganhou `aceita($paciente)`, para cada canal dizer se pode atender aquele paciente (`16d93d2`).

O aceite fica no cadastro do paciente no painel (`e1dc55f`). Beatriz avisou que no app ele entra na versão seguinte.

A escolha do fornecedor do WhatsApp é a [ADR-015](ADR-015-whatsapp-pela-cloud-api-da-meta.md).

Needs Input: por que o aceite é por paciente. As fontes registram a regra, não o motivo.

## Consequências

### Positivas

- No piloto, as faltas caíram de 18% para 11%. Helena foi autorizada a divulgar o número, desde que como "nas clínicas do piloto".
- A troca quase não mexeu no job, porque a interface de 2020 já separava o canal do envio.
- Se o WhatsApp falhar, o SMS cobre.

### Negativas

- O lembrete depende de um segundo provedor externo e de um aceite que precisa ser registrado paciente a paciente.
- Needs Input: a base de cálculo dos 18% e 11% e o custo por mensagem de cada canal. As fontes não trazem esses dados.

## Evidências

- Commits:
  - `174d1ba` (2023-09-05, canal de WhatsApp);
  - `e1dc55f` (2023-09-06, opt-in no cadastro do paciente);
  - `16d93d2` (2023-09-12, WhatsApp principal com fallback para SMS);
  - `0e38e8f` (2023-09-19, testes do fallback).
- Arquivos:
  - `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/CanalLembrete.php`, `config/lembretes.php`;
  - `app/Models/Paciente.php`;
  - `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12) e `contexto/slack/arquitetura.md` (2020-03-10). As fontes não divergem.
- O anúncio no #geral é das 10h, e o commit `16d93d2` é das 16h do mesmo dia. As fontes não explicam a ordem.
- A data é a do anúncio e do commit `16d93d2`.
