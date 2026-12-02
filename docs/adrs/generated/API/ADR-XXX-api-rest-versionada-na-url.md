# ADR-XXX: API REST versionada na URL (`/api/v1`) no mesmo monólito

**Status:** Proposed (proposta; ver nota no fim)
**Data:** 2021-02-17 (ver nota de datas no fim)

## Contexto

Em 2021-02-17, Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Beatriz observou que até então tudo era Blade e que seria preciso uma API; Rafael respondeu que ela moraria no mesmo monólito, em `routes/api.php` (slack `contexto/slack/arquitetura.md`, 10:00 a 10:03).

O app é distribuído em lojas, fora do repositório. Nas palavras de Beatriz, "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada" (10:10). Dessa premissa vem a regra de compatibilidade: não quebrar contrato; se mudar muito, nasce `/api/v2` e a v1 continua viva até o pessoal atualizar (10:11).

Em `docs/ARQUITETURA.md` (jul/2019, seção "Próximos passos") consta "App do paciente em React Native, consumindo uma API GraphQL". É um registro anterior à conversa de 2021 e não há discussão posterior sobre ele nas fontes.

## Opções consideradas

1. **REST com a versão na URL (`/api/v1/...`)**: proposta de Beatriz (10:10).
2. **REST com a versão em header**: levantada por Marcos Teixeira ("não seria mais 'correto'?", 10:13).
3. **API GraphQL**: aparece apenas em `docs/ARQUITETURA.md` (2019), como intenção futura. Não foi discutida no Slack nem aparece no código ou no git.

Needs Input: o GraphQL foi avaliado e rejeitado, ou simplesmente nunca foi perseguido?
Needs Input: houve alternativa ao estilo REST em si (RPC etc.)? As fontes não mostram discussão.

## Decisão

Rafael Lima fechou às 10:30 de 2021-02-17: "REST, /api/v1" (na mesma frase fechou também a autenticação, tratada em decisão separada). A API fica no monólito Laravel, em `routes/api.php`, sob o prefixo `v1`. A política de evolução é a descrita por Beatriz: contrato não quebra; mudança grande vira `/api/v2` com a v1 mantida.

Motivos registrados:
- Versão na URL porque o app instalado não pode ser forçado a atualizar (Beatriz, 10:10 e 10:11).
- URL em vez de header: Beatriz concordou que o header seria "até" mais correto, mas disse que a URL "é mais fácil de enxergar no log e de rotear" e que no app é só a base URL (10:15). Rafael: "vai de URL. simples" (10:16).
- API no monólito: só a afirmação de Rafael (10:03). Needs Input: por que não um serviço separado.

Implementação: o prefixo `v1` entra com `e75f608` (2021-03-04); as rotas de negócio com `c1f87bc` (2021-03-09), `5d1b376` (2021-03-11) e `b267361` (2021-03-17); os testes da v1 com `4f09b9c` (2021-03-23). Entrada em produção em 2021-03-24 (slack, Beatriz, 10:05), que não é commit. Em 2023-08-01 Beatriz registrou que o app 3.0 continua em `/api/v1` e "não precisou de v2"; no HEAD só existe a v1.

Needs Input: o que conta como "quebrar contrato" que exige v2? As fontes só dizem "se mudar muito".
Needs Input: onde está hoje o contrato da v1? O rascunho estava num workspace do Postman (2021-02-22) e o link no README estava quebrado em 2022-01-19; nenhuma fonte diz onde ficou depois.

## Consequências

**Positivas**
- A versão aparece no log e na rota, e no app é só a base URL (motivo citado por Beatriz, 10:15).
- Apps antigos instalados continuam funcionando enquanto a v1 existir; em 2023-08-01 o app 3.0 ainda usava `/api/v1` sem v2 (slack).
- A v1 evoluiu no mesmo contrato com mudanças em sua maioria aditivas: paginação da lista (`1cd87ff`, 2021-07-13), profissional e serviço no recurso de agendamento (`5da94bb`, 2021-10-05), convênio (`bc6e413`, 2022-04-11) e o campo `reagendar_de` na criação (`09c6423`, 2024-01-16).

**Negativas**
- Houve mudança de comportamento visível dentro da v1: `7be0a67` (2021-04-06) trocou a resposta de conflito de horário de 422 "Horário indisponível." para 409 "Esse horário acabou de ser ocupado." (diff do commit). O commit não cita compatibilidade. Needs Input: o app foi avisado, e havia regra para mudanças desse tipo na v1?
- O contrato fica atrelado ao monólito: a API e o painel compartilham o mesmo código e deploy (decorre de `routes/api.php` no monólito; as fontes não discutem esse efeito).
- O `docs/ARQUITETURA.md` segue descrevendo GraphQL, divergente do código e do Slack.

## Evidências

Commits (conferidos com `git cat-file -e`): `e75f608`, `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`, `7be0a67`, `1cd87ff`, `5da94bb`, `bc6e413`, `09c6423`.

Arquivos (existentes no HEAD):
- `routes/api.php`
- `app/Http/Controllers/Api/V1/AgendamentoController.php`
- `app/Http/Resources/AgendamentoResource.php`
- `tests/Feature/Api/AgendamentosTest.php`
- `docs/ARQUITETURA.md`

Rastros de onde sai o porquê:
- `contexto/slack/arquitetura.md`: 2021-02-17 10:00 a 10:30 (proposta, objeção do header, fechamento); 2021-02-22 (Postman); 2021-03-24 (produção); 2022-01-19 (link quebrado); 2023-08-01 (sem v2).
- `docs/ARQUITETURA.md` (jul/2019): menção a GraphQL.

## Notas (fora da decisão)

**Datas possíveis** (janela: 2021-02-17 a 2021-03-23): 2021-02-17 é o primeiro registro e o fechamento da decisão no Slack (adotada no cabeçalho); 2021-03-04 é o primeiro commit que implementa (`e75f608`); 2021-03-23 é o último (`4f09b9c`).

**Status proposto:** Accepted, pois a decisão foi fechada em 2021-02-17, implementada até `4f09b9c` e confirmada em uso em 2023-08-01 (slack) e no HEAD. Fica como Proposed até validação humana.

**Relação proposta:** com a decisão de Sanctum com token por dispositivo (potencial ADR `api-autenticacao-sanctum-token-opaco-por-dispositivo.md`), fechada na mesma conversa e na mesma frase de fechamento (10:30); Related, sem supersessão. Não existem ADRs formais anteriores.
