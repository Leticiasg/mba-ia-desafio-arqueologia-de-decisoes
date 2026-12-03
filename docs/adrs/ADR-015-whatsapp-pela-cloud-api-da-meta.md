---
status: Accepted
date: 2023-09-12
relates-to: ADR-014
---

# ADR-015: WhatsApp pela Cloud API da Meta, sem intermediário (BSP)

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:** relates to [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto

Com o WhatsApp virando o canal principal dos lembretes ([ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)), era preciso decidir como enviar as mensagens. O canal `WhatsAppCloud` chama a Cloud API da Meta diretamente (`174d1ba`, 2023-09-05).

O porquê só aparece no #geral de 2023-09-12. Nesse dia, Thiago, que chegou depois, perguntou: "por que direto na Cloud API da Meta e não num BSP? achei que era o caminho mais comum".

## Opções consideradas

1. **Cloud API da Meta, chamada diretamente.**
2. **Um BSP (provedor intermediário de WhatsApp).** Segundo a Juliana, o time olhou dois. Eles "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente".

Needs Input: quais foram os dois BSPs avaliados e quanto cobravam.

## Decisão

Enviar os lembretes pela Cloud API da Meta, sem BSP. Rafael explicou: "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete".

O canal usa um template aprovado (`WHATSAPP_TEMPLATE`, padrão `lembrete_consulta`), o token e o número configurados no ambiente (`config/lembretes.php`).

Needs Input: quem decidiu e quando. O código é de 2023-09-05, e a explicação só aparece uma semana depois, na conversa do #geral.

## Consequências

### Positivas

- Não há custo por mensagem além do que a Meta cobra, que era um dos motivos registrados.
- Nenhum intermediário a mais guarda dados de pacientes.
- A integração é uma chamada HTTP por lembrete (`app/Lembretes/Canais/WhatsAppCloud.php`).

### Negativas

- O template precisa ser aprovado no gerenciador da Meta, e o canal precisa de um token de acesso (`WHATSAPP_TOKEN`). Needs Input: quem cuida dos dois.
- A versão da API fica fixa na configuração (`WHATSAPP_API_VERSION`, padrão `v18.0`) e não mudou desde 2023. Needs Input: se existe acompanhamento das versões da API da Meta.

## Evidências

- Commits: `174d1ba` (2023-09-05, canal de WhatsApp pela Cloud API), `16d93d2` (2023-09-12, WhatsApp como canal principal).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `config/lembretes.php`, `.env.example`.
- Rastros: `contexto/slack/geral.md` (2023-09-12), que é o único registro do porquê. As falas da Juliana e do Rafael se complementam e não divergem.
- A data é a da conversa que registra a escolha e os motivos. O código é de `174d1ba` (2023-09-05).
