---
status: Accepted
date: 2020-03-10
depends-on: ADR-005
amended-by: [ADR-014, ADR-016]
---

# ADR-006: SMS pelo Twilio, atrás de uma interface de canal de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - depends on [ADR-005](ADR-005-lembretes-por-fila-no-redis.md)
  - amended by [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)
  - amended by [ADR-016](ADR-016-remocao-do-canal-de-email.md)

A dependência da ADR-005 é técnica: `850b301` põe a interface dentro do job da fila. Nenhuma conversa fala em dependência.

## Contexto

Até março de 2020, o lembrete só saía por e-mail. Em 2020-03-10, no #arquitetura, Helena contou que tinha conversado com seis clínicas naquela semana e que todas diziam a mesma coisa: o paciente não lê e-mail. Segundo ela, a Odonto Vila Mariana mediu 22% de faltas em fevereiro. As clínicas pediam SMS, e muitas pediam WhatsApp. Juliana respondeu que "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido".

Helena também pediu: "um dia vai ter WhatsApp, deixa preparado".

## Opções consideradas

1. **SMS por um provedor externo, com o envio isolado atrás de uma interface.**
2. **Continuar só no e-mail, melhorando texto e horário**, com um aviso 24 horas antes e outro 2 horas antes. A proposta foi do Marcos. Helena respondeu que "não é questão de horário", porque o paciente não abre o e-mail, e Rafael concordou: "ficar só no e-mail não resolve as faltas".
3. **WhatsApp.** Ficou para depois, porque o canal oficial era burocrático na época.

Sobre o provedor, Rafael registrou: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro".

Needs Input: se algum outro provedor de SMS foi comparado com o Twilio.

## Decisão

Mandar lembretes por SMS pelo Twilio. Para isso, o job deixa de chamar o meio de envio direto e passa a usar uma interface, `CanalLembrete`, com `nome()` e `enviar($paciente, $mensagem)`. Cada meio vira uma implementação:

- o e-mail passa a ser `EmailCanal`, criado em `850b301`, que substitui o `app/Mail/LembreteConsulta.php`;
- o SMS é `SmsTwilio` (`8aad430`);
- o WhatsApp seria "só mais uma" implementação, nas palavras do Rafael.

Quanto a quem escolhe o canal, Juliana perguntou se seria a clínica, nas configurações. Rafael respondeu: "por enquanto simples: um canal pra todo mundo, configurado no .env" (`ecca671`).

Rafael fez a interface no mesmo dia, e Marcos ligou o Twilio. O SMS entrou em produção em 2020-03-16, primeiro nas três parceiras.

## Consequências

### Positivas

- Em 2023, o WhatsApp entrou como mais uma implementação da interface. Nas palavras de Marcos, "quase não mexemos no job", e Juliana resumiu: "a interface de 2020 se pagou" (#geral, 2023-09-12). Ver [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md).
- Desenvolvimento e testes usam um canal que só escreve no log, sem chamar provedor real (`8e6ba6a`).

### Negativas

- Cada SMS tem custo. Em 2023, Rafael descreveu o SMS como "caro por mensagem" e lido "muito menos que whatsapp". Needs Input: o custo por mensagem. A planilha que Marcos prometeu em 2020-03-11 não está nas fontes.
- O envio passou a depender da disponibilidade do Twilio. Em 2024-03-11, timeouts do Twilio somados a tempos mal ajustados (job com 120 segundos, worker com 60) deixaram jobs presos e SMS repetidos (Slack, 2024-03-12).
- Needs Input: o efeito do SMS sobre as faltas entre 2020 e 2023. A única medição nas fontes é a do piloto de WhatsApp de 2023, que não isola o SMS.

## Evidências

- Commits:
  - `850b301` (2020-03-10, interface de canal e `EmailCanal`);
  - `8aad430` (2020-03-12, canal de SMS pelo Twilio);
  - `ecca671` (2020-03-16, configuração dos lembretes no env);
  - `8e6ba6a` (2020-07-08, canal de log para desenvolvimento).
- Arquivos:
  - `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `config/lembretes.php`;
  - `app/Lembretes/Canais/EmailCanal.php`, que existiu até `5b4aca3`;
  - `app/Mail/LembreteConsulta.php`, removido em `850b301`.
- Rastros:
  - `contexto/slack/arquitetura.md` (2020-03-10, 2020-03-11, 2020-03-16, 2024-03-12);
  - `contexto/slack/geral.md` (2023-09-12).

  As fontes não divergem sobre o motivo. O `docs/ARQUITETURA.md`, de 2019, ainda fala só em e-mail.
- A data é a da conversa no Slack e do commit `850b301`, no mesmo dia.
