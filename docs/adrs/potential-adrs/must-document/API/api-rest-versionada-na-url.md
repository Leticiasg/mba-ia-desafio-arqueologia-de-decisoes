# Potential ADR: API REST versionada na URL (`/api/v1`) no mesmo monólito

**Module**: API
**Category**: Architecture (protocolo/estilo de API e política de compatibilidade de contrato)
**Priority**: Must Document (Score: 135)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: 2021-02-17, `contexto/slack/arquitetura.md` (10:00 a 10:30), proposta de Beatriz Nogueira e fechamento de Rafael Lima.
- **Último commit que implementa**: `4f09b9c` (2021-03-23, testes da v1). O prefixo `v1` entra em `e75f608` (2021-03-04); as rotas de negócio entram em `c1f87bc` (2021-03-09), `5d1b376` (2021-03-11) e `b267361` (2021-03-17).
- **Entrada em produção**: 2021-03-24 (slack, Beatriz). Não é commit.
- **Confirmação posterior (não é implementação)**: 2023-08-01, slack: o app 3.0 continua em `/api/v1`, "não precisou de v2".

Hashes conferidos com `git cat-file -e`: `e75f608`, `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`.

## Existing ADR Context

Nenhum ADR formal existe (`docs/adrs/generated/` ausente). Relacionada a "Sanctum com token por dispositivo" (mesmo dia, mesma conversa; ver `Related Potential ADRs`). Ficam como decisões separadas porque têm alternativas e motivos próprios.

## What Was Identified

A API do app do paciente é REST, com a versão na URL (`/api/v1/...`), e mora no mesmo monólito Laravel em `routes/api.php`, sem serviço separado. O escopo da v1 era: ver horários livres, marcar, listar e cancelar agendamentos (slack 2021-02-17). O HEAD tem `POST /auth/token`, `GET /horarios`, `GET|POST /agendamentos` e `DELETE /agendamentos/{id}` sob `Route::prefix('v1')`.

A política que acompanha a escolha: não quebrar contrato; se mudar muito, nasce `/api/v2` e a v1 continua viva até o pessoal atualizar. Hoje só existe a v1 (nenhum `v2` em `routes/api.php` nem no git).

## Por quê (rastro: `contexto/slack/arquitetura.md`, 2021-02-17)

- Versão na URL porque "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada" (Beatriz, 10:10 e 10:11).
- URL em vez de header: Marcos perguntou se header não seria "mais correto"; Beatriz respondeu que sim, mas a URL "é mais fácil de enxergar no log e de rotear" e no app é só a base URL; Rafael: "vai de URL. simples" (10:13 a 10:16).
- API no monólito: Rafael, "a api mora no mesmo monolito, em routes/api.php" (10:03). Sem justificativa registrada além da afirmação. Needs Input: por que não um serviço separado.

## Alternativas (só as que aparecem nas fontes)

- Versão no header: citada e descartada pelos motivos acima.
- GraphQL: **só** em `docs/ARQUITETURA.md` (jul/2019, "Próximos passos: App do paciente em React Native, consumindo uma API GraphQL"). Nenhuma discussão sobre abandonar GraphQL em nenhuma fonte; nada de GraphQL no código ou no git. Needs Input: se o GraphQL foi avaliado e rejeitado ou simplesmente nunca perseguido. O doc de 2019 é rastro desatualizado e não deve ser lido como decisão.
- Estilo REST em si (versus RPC etc.): sem alternativas discutidas. Needs Input.

## Why This Might Deserve an ADR (3 Es)

- **Estrutural**: sim. Define o contrato externo com um cliente que o time não controla (app em lojas, fora do repo) e a regra de evolução.
- **Evidente**: sim. Quem mexer em `routes/api.php` ou em `AgendamentoResource` precisa saber que mudar resposta quebra apps instalados. O README de 2022 já tinha link de doc da API quebrado (slack 2022-01-19), e o contrato vivia num workspace do Postman (2021-02-22), fora do repositório.
- **Estável**: sim. 2021-03 até hoje (2025), sem v2.
- Cost to change: alto (depende da base instalada de apps). Categoria Step 0 (protocolo/estilo de API).
- Pontuação: 75 (base) + Escopo 20 + Custo de mudança 25 + Conhecimento 15 = 135.

## Evidence Found in Codebase

### Key Files
- `routes/api.php` - grupo `Route::prefix('v1')` com `auth:sanctum` e `tenant`.
- `app/Http/Controllers/Api/V1/*` (`AuthController`, `AgendamentoController`, `HorarioController`).
- `app/Http/Resources/AgendamentoResource.php` - formato público da resposta (`5da94bb` acrescentou profissional e serviço em 2021-10-05; `bc6e413` convênio em 2022-04-11).
- `tests/Feature/Api/*` - contrato testado (`4f09b9c`, depois reescritos em `9356b12`).

### Impact Analysis (git)
- Evolução dentro da v1, a maioria aditiva: paginação da lista (`1cd87ff`, 2021-07-13), campo `reagendar_de` em `POST /agendamentos` (`09c6423`, 2024-01-16).
- **Mudança de comportamento visível dentro da v1**: `7be0a67` (2021-04-06) trocou a resposta de conflito de horário de 422 "Horário indisponível." para 409 "Esse horário acabou de ser ocupado." duas semanas depois de entrar em produção. O commit não cita compatibilidade; nenhuma fonte diz se o app foi avisado. Needs Input: se havia regra para mudanças desse tipo na v1.
- `9356b12` (2022-07-12) mexeu em como a API identifica a clínica (ver ADR potencial de Sanctum/tenant), sem mudar o contrato de rotas.

## Questions to Address in ADR (if created)

- Quem escolheu REST e por que não outro estilo? (Needs Input além do que está em 2021-02-17.)
- Por que a API ficou dentro do monólito e não separada? (Needs Input.)
- O GraphQL do doc de 2019 foi avaliado? (Needs Input.)
- O que conta como "quebrar contrato" que exige v2? O 422 para 409 conta?
- Onde está hoje o contrato da v1 (Postman de 2021 não está no repo)? (Needs Input.)

## Related Potential ADRs
- `./api-autenticacao-sanctum-token-opaco-por-dispositivo.md` (mesmo dia, mesma conversa).

## Additional Notes

Divergência de fontes sobre o *estilo* de API: `docs/ARQUITETURA.md` (2019) prevê GraphQL; o slack (2021) e o código mostram REST. Não é divergência de motivo; é doc obsoleto. O código vence.
