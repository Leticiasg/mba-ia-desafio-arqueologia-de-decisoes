# ADR-XXX: WhatsApp como canal principal dos lembretes, SMS como fallback e opt-in por paciente

**Status:** Proposed
**Data:** 2023-09-12

## Contexto

Em 2020-03-10 as faltas estavam em 22% (Odonto Vila Mariana, citada por Helena) e o canal único era o e-mail. A equipe adotou SMS via provedor externo. Helena registrou que muitas clínicas pediam WhatsApp, e Juliana respondeu que o WhatsApp oficial "hoje é bem burocrático", enquanto o SMS saía rápido. Helena pediu deixar preparado "um dia vai ter WhatsApp", e Rafael criou uma interface de canal para o job não chamar um provedor direto.

Em 2023-09-12, Rafael anunciou no Slack que o WhatsApp passava a ser o canal principal dos lembretes em todas as clínicas, com SMS de fallback, e que o WhatsApp só vai para paciente com aceite (`aceita_whatsapp`) marcado. Segundo ele, o piloto de julho e agosto (40 clínicas) reduziu as faltas de 18% para 11%. Não há registro da época do piloto, nem no Slack nem no git.

## Opções consideradas

1. **WhatsApp como canal principal, SMS como fallback, com aceite por paciente** (a adotada).
2. **Continuar só no SMS.** Thiago perguntou por que não ficar nele "já que funcionava". Rafael respondeu que o SMS "é o 18% do piloto", "é caro por mensagem e paciente lê muito menos que whatsapp".
3. **E-mail com ajuste de texto e horário (24h e 2h antes).** Proposta de Marcos em 2020 para evitar SMS. Helena e Rafael a rejeitaram na época porque o paciente não abre o e-mail. É anterior à decisão de 2023 e não foi rediscutida nela.

Needs Input: não há fonte sobre outras alternativas de ordem dos canais ou de política de fallback além das regras descritas por Rafael.

## Decisão

O WhatsApp é o primeiro canal da cadeia de envio, e o SMS é o segundo. O WhatsApp só é usado para pacientes com `aceita_whatsapp` marcado. Sem aceite, ou se o envio por WhatsApp falhar, o lembrete sai por SMS "como antes" (Rafael, 2023-09-12 10:01). Se todos os canais falham, o envio lança uma falha e o job reentra na fila (`CanalComFallback.php`). A cadeia está em `config/lembretes.php` como `['whatsapp', 'sms']`.

O canal entrou como mais uma implementação da interface de canal de 2020, com uma cadeia que tenta o WhatsApp e cai para o SMS; segundo Marcos, "quase não mexemos no job". O aceite fica no cadastro do paciente no painel, e no app "entra na próxima versão" (Beatriz).

## Consequências

Positivas
- Faltas de 18% para 11% nas 40 clínicas do piloto (declaração de Rafael; Helena liberou divulgar com a ressalva "nas clínicas do piloto").
- O SMS continua como rede de segurança quando o WhatsApp falha ou o paciente não aceitou.
- O job quase não mudou (Marcos). Juliana: "a interface de 2020 se pagou".

Negativas
- Needs Input: as fontes não registram consequências negativas da decisão em si (custo comparado, paciente sem aceite ou sem telefone, falhas em produção).

Needs Input: por que o aceite é por paciente? As fontes dizem o que ele faz, não quem o exigiu nem por quê (política da Meta, LGPD, pedido de clínica?).
Needs Input: onde rodou o piloto de julho e agosto de 2023? O primeiro commit do canal é de 2023-09-05 e não há outro registro de WhatsApp no repositório.
Needs Input: qual a base de cálculo dos 18% e 11% (período, controle, critério de seleção das clínicas)? A frase "o SMS é o 18% do piloto" é ambígua, e a fonte é uma mensagem de chat.
Needs Input: qual era o custo por mensagem de SMS e de WhatsApp? Só há a afirmação "é caro".

## Evidências

Commits (conferidos com `git cat-file -e`, presentes na `main`):
- `174d1ba` (2023-09-05): canal de WhatsApp pela Cloud API.
- `e1dc55f` (2023-09-06): opt-in de WhatsApp no cadastro do paciente.
- `16d93d2` (2023-09-12 16:00): WhatsApp como canal principal com fallback para SMS (último commit que implementa).
- `0e38e8f` (2023-09-19): teste do fallback.

Arquivos (existem no HEAD):
- `app/Lembretes/CanalComFallback.php`
- `config/lembretes.php`
- `app/Lembretes/Canais/WhatsAppCloud.php`
- `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`
- `tests/Unit/CanalComFallbackTest.php`

Rastros do porquê:
- `contexto/slack/geral.md`, 2023-09-12 10:00 a 10:32 (anúncio, números do piloto, pergunta de Thiago e resposta de Rafael, divulgação).
- `contexto/slack/arquitetura.md`, 2020-03-10 10:03 a 10:24 (pedido de WhatsApp pelas clínicas, "bem burocrático", interface de canal).

## Notas (fora do corpo da decisão)

Data. A data escolhida, 2023-09-12, é a do anúncio no Slack e a do último commit que implementa (`16d93d2`, 16:00), dentro da janela (primeiro registro 2020-03-10; fim 2023-09-12). Outras datas possíveis na janela: 2023-09-05 (`174d1ba`, canal), 2023-09-06 (`e1dc55f`, opt-in). Por registro, o anúncio é às 10:00 e o commit que liga a cadeia às 16:00 do mesmo dia; não está claro se o commit foi tardio em relação a algo já em produção.

Status. Proposta: Accepted (anunciado e em uso desde 2023-09-12, sem registro de reversão no repositório). A decisão final é de quem revisar.

Relações propostas (a confirmar):
- A decisão de usar a Cloud API direta da Meta em vez de BSP (discutida em `geral.md`, 2023-09-12 10:20 a 10:27) é outra ADR; relação sugerida: relacionada.
- A interface de canal de 2020 (`arquitetura.md`, 2020-03-10 10:24) e a adoção do SMS via Twilio: relacionadas, com esta ADR estendendo a cadeia de canais.
- A remoção do e-mail (`5b4aca3`, "remove canal de e-mail dos lembretes") é posterior a esta cadeia no histórico e define o que acontece sem telefone; relacionada.
