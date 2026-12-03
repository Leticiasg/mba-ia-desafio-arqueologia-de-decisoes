---
status: Accepted
date: 2023-12-05
amends: ADR-006
relates-to: ADR-014
---

# ADR-016: E-mail deixa de ser canal de lembrete

- **Status:** Accepted
- **Data:** 2023-12-05
- **Relações:**
  - amends [ADR-006](ADR-006-sms-pelo-twilio-atras-da-interface-de-canal.md)
  - relates to [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto

O lembrete nasceu por e-mail em 2019. Em 2020, o e-mail virou uma das implementações da interface `CanalLembrete` (`EmailCanal`), ao lado do SMS ([ADR-006](ADR-006-sms-pelo-twilio-atras-da-interface-de-canal.md)). Até setembro de 2023, o canal em uso era um só, escolhido pela variável `LEMBRETES_CANAL` do `.env`, com o SMS como padrão.

Em 2023-09-12, o commit `16d93d2`, que pôs o WhatsApp como canal principal ([ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)), trocou essa variável por uma lista fixa em `config/lembretes.php`: `['whatsapp', 'sms']`. O e-mail ficou fora da lista. No mesmo commit, o `EmailCanal` ainda ganhou o método `aceita()`. Três meses depois, `5b4aca3` (2023-12-05) apagou o arquivo.

## Opções consideradas

Needs Input: que opções foram discutidas. Por exemplo, manter o e-mail como último recurso da cadeia. Nenhuma fonte registra a conversa.

## Decisão

O e-mail deixa de ser canal de lembrete. A partir de `16d93d2`, a cadeia de envio tem só WhatsApp e SMS. Em `5b4aca3`, o código do canal de e-mail foi removido.

Needs Input: o motivo. Nenhum rastro trata da retirada. O que existe são falas de 2020 sobre o paciente não ler e-mail (Slack, 2020-03-10). Elas explicam por que o e-mail deixou de ser o canal único, não por que foi removido.

## Consequências

### Positivas

- Há um canal a menos para manter. Mais tarde, o compose de desenvolvimento perdeu o Mailhog, que mostrava os e-mails (`9ca4b39`, 2024-06-11). As fontes não ligam as duas mudanças.

### Negativas

- O paciente sem telefone fica sem canal de lembrete, porque WhatsApp e SMS dependem do número. O cadastro do painel exige telefone (`app/Http/Controllers/PacienteController.php`, desde `f29ed12`), mas a coluna do banco aceita vazio, então o caso só surge por outro caminho. Needs Input: se isso foi considerado.

## Evidências

- Commits:
  - `2187466` (2019-06-04, lembrete por e-mail);
  - `850b301` (2020-03-10, `EmailCanal` como implementação da interface);
  - `ecca671` (2020-03-16, SMS vira o padrão);
  - `16d93d2` (2023-09-12, lista de canais sem o e-mail);
  - `5b4aca3` (2023-12-05, remove o canal de e-mail).
- Arquivos: `config/lembretes.php`, `app/Lembretes/FabricaDeCanais.php` e `app/Lembretes/Canais/EmailCanal.php`, que existiu de `850b301` até `5b4aca3`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10, contexto anterior) e `contexto/slack/geral.md` (2023-09-12, que anuncia WhatsApp e SMS sem citar o e-mail). Não há rastro do motivo da retirada.
- A data é a do commit `5b4aca3` (2023-12-05), que remove o canal de e-mail. Antes dele, o padrão já era o SMS desde `ecca671` (2020-03-16), e `16d93d2` (2023-09-12) tirou a possibilidade de escolher o e-mail. A janela vai de `16d93d2` a `5b4aca3`.
