# ADR-XXX: SMS pelo Twilio atrás da interface CanalLembrete

**Status:** Proposed
**Data:** 2020-03-10

## Contexto

Até março de 2020 o paciente recebia o lembrete de consulta só por e-mail, enviado direto pelo comando de lembretes (`docs/ARQUITETURA.md`, seção "Lembretes"; esse documento descreve o estado anterior à decisão). Em 2020-03-10, no #arquitetura, Helena Duarte relatou que, em conversas com 6 clínicas na semana, todas diziam que o paciente não lê e-mail. Ela citou que a Odonto Vila Mariana mediu faltas de 22% em fevereiro (dado de segunda mão, sem fonte primária). As clínicas pediam SMS e muitas pediam WhatsApp.

Em paralelo, a equipe queria que o envio não ficasse preso a um meio: Helena pediu "um dia vai ter WhatsApp, deixa preparado", e Rafael Lima propôs que o job de lembrete não chamasse o provedor diretamente.

Needs Input: não há fonte sobre o volume de lembretes ou de clínicas atendidas em 2020, nem sobre prazo ou restrição de negócio além das faltas citadas.

## Opções consideradas

1. **Adicionar SMS por provedor externo (Twilio) e isolar o envio atrás de uma interface `CanalLembrete`** (escolhida).
2. **Manter só o e-mail e melhorar texto e horário**, com aviso 24 h e 2 h antes (proposta de Marcos Teixeira). Helena respondeu que "não é questão de horário" porque o paciente não abre o e-mail; Rafael concordou.
3. **WhatsApp oficial**: adiado. Juliana Prado: "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido". Foi retomado em 2023 (outra decisão).

Sobre provedores de SMS, a única menção é Rafael: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro".
Needs Input: algum outro provedor de SMS foi comparado com o Twilio?
Needs Input: a alternativa de chamar o provedor direto do job só aparece como o que se queria evitar; não há registro de que tenha sido avaliada como opção.

## Decisão

Adotar SMS como novo meio de lembrete, usando o Twilio como provedor, e criar a interface `CanalLembrete` para que o job não conheça o meio de envio. O e-mail passa a ser uma implementação da interface, o SMS é outra, e o WhatsApp seria "só mais uma" (Rafael, 2020-03-10 10:24).

Motivos registrados nas fontes:
- Ficar só no e-mail não resolve as faltas (Helena e Rafael, 2020-03-10).
- Provedor externo em vez de construção própria, e Twilio pela API simples e por oferecer número brasileiro (Rafael).
- Deixar preparado para o WhatsApp (Helena); a interface foi a forma de fazer isso (Rafael).

Escolha do canal: "por enquanto simples: um canal pra todo mundo, configurado no .env" (Rafael, 2020-03-10 10:27), em resposta à pergunta de Juliana sobre escolha por clínica. Divisão do trabalho: Rafael fez a interface no mesmo dia; Marcos plugou o Twilio. A conta do Twilio foi criada em 2020-03-11. O SMS foi para produção em 2020-03-16, primeiro em 3 clínicas parceiras e o restante na semana seguinte, se não houvesse problema (Marcos).

Needs Input: a escolha por canal ou por clínica foi reavaliada depois de 2020? Hoje a lista de canais é fixa na configuração, sem variável de ambiente, e nenhuma fonte diz se isso é intencional.

## Consequências

Positivas
- O WhatsApp entrou em 2023 como mais uma implementação da interface, "quase não mexemos no job" (Marcos, 2023-09-12). Juliana: "a interface de 2020 se pagou". O job não aparece entre os arquivos do commit `174d1ba`.
- O SMS continua em uso como fallback do WhatsApp (Rafael, 2023-09-12).
- Em dev e testes existe um canal de log no lugar dos canais reais (`8e6ba6a`).

Negativas ou custos registrados
- A assinatura da interface mudou: a discussão de 2020 previa só o envio; o HEAD tem também `nome()` e `aceita(Paciente)`, adicionados em `16d93d2` para a cadeia de fallback.
- O e-mail deixou de ser canal de lembrete (`5b4aca3`, 2023-12-05).
- Rafael (2023-09-12) descreve o SMS como "caro por mensagem" e lido "muito menos que whatsapp". Needs Input: custo por SMS; Marcos prometeu uma planilha em 2020-03-11, que não está nas fontes.
- Em 2024-03-11 o Twilio ficou instável (timeouts); houve jobs presos e SMS possivelmente repetidos, e Thiago Fonseca ajustou timeout e tentativas (Slack #arquitetura, 2024-03-12).
- Needs Input: efeito medido do SMS sobre as faltas entre 2020 e 2023. A única medição citada é o piloto de WhatsApp de 2023 (faltas de 18% para 11% em 40 clínicas), que não isola o SMS.

## Evidências

Commits (conferidos com `git cat-file -e`, todos na `main`):
- `850b301` (2020-03-10): interface `CanalLembrete` e canal de e-mail como implementação.
- `8aad430` (2020-03-12): canal de SMS pelo Twilio.
- `ecca671` (2020-03-16): configuração dos lembretes no env; último commit que implementa a decisão.
- `8e6ba6a` (2020-07-08): canal de log para dev.
- `16d93d2` (2023-09-12): `nome()`, `aceita()` e cadeia de fallback.
- `174d1ba` (2023-09-05): canal de WhatsApp.
- `5b4aca3` (2023-12-05): remoção do canal de e-mail.

Arquivos (existem no HEAD):
- `app/Lembretes/CanalLembrete.php`
- `app/Lembretes/Canais/SmsTwilio.php`
- `app/Lembretes/FabricaDeCanais.php`
- `config/lembretes.php`
- `app/Jobs/EnviarLembreteAgendamento.php`

Rastros do porquê:
- `contexto/slack/arquitetura.md`, 2020-03-10 10:02 a 10:31; 2020-03-11 14:10 a 14:15; 2020-03-16 11:45; 2024-03-12 09:50 a 10:01.
- `contexto/slack/geral.md`, 2023-09-12 10:00 a 10:24 (retrospectiva, de memória, em chat).
- `docs/ARQUITETURA.md`, seção "Lembretes" (estado anterior, só e-mail).

## Notas do gerador (fora do corpo da decisão)

- Data: 2020-03-10 é a do primeiro registro (Slack 10:02) e do commit `850b301`. Outras datas possíveis dentro da janela: 2020-03-12 (`8aad430`, SMS implementado), 2020-03-16 (`ecca671` e produção), 2023-09-12 (`16d93d2`, se a ADR for lida como a da interface consolidada).
- Fusão: esta ADR junta os potenciais `interface-canal-lembrete-para-trocar-canais-de-envio.md` e `canal-sms-via-twilio.md`, conforme pedido. Os dois arquivos não foram movidos nem alterados.
- Divergência de fontes: `docs/ARQUITETURA.md` diz que o paciente só recebe e-mail, o que contradiz o código e o Slack posteriores a 2020-03. O documento é anterior à decisão e não foi atualizado; as demais fontes não divergem sobre o motivo.
- Status proposto: Accepted, pois a decisão foi implementada em 2020-03 e segue em uso (SMS como fallback no HEAD). O status final fica com a equipe.
- Relações propostas: relacionada à ADR sobre envio assíncrono de lembretes com fila Redis (o job já era enfileirado em `850b301`) e à ADR do WhatsApp como canal principal com fallback para SMS e opt-in (`174d1ba`, `16d93d2`; Slack 2023-09-12 cita a interface de 2020). Não há evidência de que o WhatsApp a substitua; o SMS continua como fallback.
