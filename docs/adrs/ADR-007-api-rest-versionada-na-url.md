---
status: Accepted
date: 2021-02-17
relates-to: ADR-002
---

# ADR-007: API REST para o app do paciente, versionada na URL e dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:** relates to [ADR-002](ADR-002-monolito-laravel-com-painel-blade.md)

## Contexto

Em 2021-02-17, Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Beatriz lembrou que até ali tudo era Blade e que o app precisaria de uma API. Rafael respondeu que ela moraria no mesmo monólito, em `routes/api.php`.

O app é distribuído pelas lojas. Beatriz explicou o problema: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada".

O `docs/ARQUITETURA.md`, de 2019, falava em um app "consumindo uma API GraphQL". Esse plano não aparece em nenhuma conversa de 2021 nem no código.

## Opções consideradas

1. **REST com a versão na URL (`/api/v1/...`).** Proposta da Beatriz.
2. **REST com a versão num header.** Marcos perguntou se não seria mais "correto". Beatriz respondeu que "até seria", mas que na URL "é mais fácil de enxergar no log e de rotear", e no app é só a base URL.
3. **GraphQL.** Só aparece como plano no documento de 2019. Needs Input: se o GraphQL foi avaliado e descartado ou se simplesmente deixou de ser considerado.

## Decisão

API REST no monólito Laravel, em `routes/api.php`, com o prefixo `v1`. Rafael fechou às 10h30: "fechado: REST, /api/v1, Sanctum com um token por dispositivo". A autenticação é outra decisão, a [ADR-008](ADR-008-autenticacao-do-app-com-sanctum.md).

A regra de evolução também saiu da conversa. O contrato não pode quebrar: se mudar muito, nasce a `/api/v2`, e a v1 continua viva até os pacientes atualizarem o app.

A v1 foi para produção em 2021-03-24.

Needs Input: por que a API ficou no monólito e não num serviço separado. A única fonte é a frase do Rafael.

Needs Input: o que conta como "mudar muito". As fontes não definem.

## Consequências

### Positivas

- A versão aparece no log e na rota, e no app basta trocar a base URL, como a Beatriz queria.
- A URL da v1 continua a mesma. Em 2023-08-01, Beatriz registrou que o app 3.0 seguia em `/api/v1` e "não precisou de v2". No HEAD, só existe a v1.
- O reagendamento entrou como campo opcional, `reagendar_de`, no `POST /agendamentos` (`09c6423`), sem tirar nada da v1.

### Negativas

- Houve mudança de comportamento dentro da v1. O commit `7be0a67` (2021-04-06) trocou a resposta de horário ocupado de 422 para 409, duas semanas depois da entrada em produção. Outras duas mudanças tiraram algo da resposta:
  - `1cd87ff` (2021-07-13) passou a devolver a lista de agendamentos em páginas de 20;
  - `5da94bb` (2021-10-05) trocou `profissional_id` e `servico_id` por objetos `profissional` e `servico`.
- Needs Input: se o app foi avisado dessas mudanças e se havia regra para elas. A conversa de 2021-02-17 dizia que o contrato não podia quebrar.
- Needs Input: onde está hoje o contrato da v1. Em 2021 o rascunho estava num workspace do Postman (Slack, 2021-02-22), e em 2022-01-19 o link no README estava quebrado e foi arrumado. Desde `dafd64b` (2025-09-16), o `README.md` do sistema listava as rotas e os campos de entrada. Nenhuma fonte diz onde fica o contrato completo, com respostas e erros.

## Evidências

- Commits:
  - `4381c6b` (2021-03-02, instala o Sanctum);
  - `e75f608` (2021-03-04, login por token, primeira rota `v1`);
  - `c1f87bc` (2021-03-09, horários livres);
  - `5d1b376` (2021-03-11, agendamentos do paciente);
  - `b267361` (2021-03-17, cancelamento);
  - `4f09b9c` (2021-03-23, testes da v1);
  - `7be0a67` (2021-04-06, 409 no conflito);
  - `1cd87ff` (2021-07-13, paginação);
  - `5da94bb` (2021-10-05, troca dos campos de id por objetos);
  - `09c6423` (2024-01-16, reagendamento).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-02-22, 2021-03-24, 2022-01-19, 2023-08-01). O `docs/ARQUITETURA.md` (2019) previa GraphQL, o que diverge do Slack e do código. A ADR segue o Slack e o código, que registram o que foi feito. O documento de 2019 trazia só uma intenção.
- A data é a da conversa que fechou a decisão. A implementação vai até `4f09b9c` (2021-03-23).
