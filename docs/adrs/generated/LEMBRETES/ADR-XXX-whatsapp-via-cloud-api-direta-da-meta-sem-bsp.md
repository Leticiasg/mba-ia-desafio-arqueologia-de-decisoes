# ADR-XXX: WhatsApp via Cloud API direta da Meta, sem BSP

**Status:** Proposed
**Date:** 2023-09-05

## Contexto

O módulo de lembretes passou a enviar lembretes de consulta por WhatsApp. Era preciso escolher o fornecedor de acesso: chamar a Cloud API da Meta diretamente ou contratar um BSP (intermediário oficial). O canal foi implementado no commit `174d1ba` (2023-09-05), usando uma chamada HTTP à API da Meta com token do app e uma mensagem de template aprovada, sem intermediário.

A discussão sobre BSP não aparece antes do código. Ela surge em retrospectiva, no Slack #geral em 2023-09-12, quando Thiago, que "chegou depois", perguntou por que não se usou um BSP, "achei que era o caminho mais comum".

Este registro trata só do fornecedor. A escolha do WhatsApp como canal principal, com fallback para SMS, é outra decisão.

## Opções consideradas

1. Cloud API direta da Meta, sem intermediário (adotada).
2. BSP. Juliana diz que foram olhados dois BSPs; as fontes não os nomeiam. Needs Input: quais BSPs e quais preços.

## Decisão

Usar a Cloud API da Meta diretamente, com template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete (`174d1ba`).

Motivos, segundo as fontes (Slack #geral, 2023-09-12):

- Juliana Prado (10:24): os BSPs "cobram por mensagem em cima do que a meta já cobra" e seria "mais um intermediário guardando dado de paciente".
- Rafael Lima (10:25): a Cloud API direta "ficou simples": template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.

As fontes não divergem; os dois motivos são complementares (custo e dado de paciente, de um lado; simplicidade, de outro). Needs Input: quem tomou a decisão, já que ela aparece no código antes da conversa.

## Consequências

Positivas (citadas nas fontes):

- Simplicidade de integração: uma chamada HTTP por lembrete e template aprovado no gerenciador da Meta (Rafael).
- Sem cobrança adicional por mensagem de um BSP sobre a da Meta (Juliana).
- Sem um intermediário a mais guardando dado de paciente (Juliana).

Negativas / observações do código (não há consequências negativas registradas nas fontes):

- A versão da API vem de variável de ambiente, com padrão `v18.0` em `config/lembretes.php`. Nenhum commit atualiza esse valor desde 2023-09 (confirmado só no histórico até o HEAD).
- O texto inteiro do lembrete vai como único parâmetro do template.

Needs Input: quem cuida da aprovação do template na Meta e da renovação do token e da versão da API; nenhuma fonte diz.
Needs Input: como a Meta trata os dados do paciente do ponto de vista da LGPD; as fontes só citam o risco do "intermediário guardando dado".

## Evidências

Commits (conferidos com `git cat-file -e`, ambos na `main`):

- `174d1ba` (2023-09-05): feat: canal de whatsapp pela cloud api. Cria o canal e a configuração.
- `16d93d2` (2023-09-12): feat: whatsapp como canal principal com fallback para sms. Ajusta o canal e uma linha da configuração; pertence à outra decisão.

Arquivos (existem no HEAD):

- `app/Lembretes/Canais/WhatsAppCloud.php`
- `config/lembretes.php` (bloco `whatsapp`, linha 11 com a versão da API)

Rastros do porquê:

- `contexto/slack/geral.md`, 2023-09-12, 10:15 a 10:27 (pergunta de Thiago e respostas de Juliana e Rafael).
- `docs/ARQUITETURA.md`, `docs/postmortems/`, atas e e-mails: nenhuma menção a BSP ou à Cloud API.

## Notas

- Data: janela da decisão vai de 2023-09-05 (`174d1ba`, primeiro registro e commit que implementa) a 2023-09-12 (Slack e `16d93d2`). Adotada 2023-09-05, a do commit que implementa a escolha. Opção alternativa: 2023-09-12, data do único rastro do porquê.
- Status: Proposed, por falta de confirmação de quem decidiu. Proposta: Accepted se alguém da época confirmar, pois o canal está em produção no HEAD.
- Relação proposta com outra ADR: a ADR sobre WhatsApp como canal principal com fallback para SMS e opt-in (`16d93d2`, `e1dc55f`, Slack #geral 2023-09-12 10:18) é complementar, pois define o canal, enquanto esta define o fornecedor. Não há supersessão.
