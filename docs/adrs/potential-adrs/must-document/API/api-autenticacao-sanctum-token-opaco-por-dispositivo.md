# Potential ADR: Autenticação da API com Laravel Sanctum (token opaco no banco, um por dispositivo)

**Module**: API
**Category**: Security / Architecture
**Priority**: Must Document (Score: 130)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: 2021-02-17, `contexto/slack/arquitetura.md` (10:20 a 10:30): proposta de JWT, contra-argumentos, escolha de Sanctum.
- **Último commit que implementa**: `e75f608` (2021-03-04, login do paciente por token). Instalação do pacote em `4381c6b` (2021-03-02). Uso nas rotas em `c1f87bc`, `5d1b376`, `b267361` (março/2021); em produção 2021-03-24 (slack).
- **Ajuste posterior que toca o mesmo tema, sem discussão**: `40d1dc9` (2023-07-11, upgrade para Laravel 10 e Sanctum 3.3) traz a migration `2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`.

Hashes conferidos com `git cat-file -e`: `4381c6b`, `e75f608`, `c1f87bc`, `5d1b376`, `b267361`, `40d1dc9`.

## Existing ADR Context

Nenhum ADR formal. Relacionado ao ADR potencial de REST versionada (mesma conversa).

## What Was Identified

O app do paciente se autentica por `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug) e `dispositivo` opcional. O servidor devolve um token opaco do Laravel Sanctum (`$paciente->createToken($dados['dispositivo'] ?? 'app')`), guardado na tabela `personal_access_tokens`; as demais rotas usam `auth:sanctum`. `Paciente` usa `HasApiTokens`.

## Por quê (rastro: `contexto/slack/arquitetura.md`, 2021-02-17)

- Beatriz propôs JWT com `tymon/jwt-auth` ("que eu usava no meu emprego anterior").
- Juliana: JWT stateless é difícil de revogar (paciente perde o celular, clínica bloqueia o paciente).
- Beatriz: blacklist em cache ou token curto com refresh. Rafael: "aí a gente reinventa sessão em cima de jwt"; Sanctum guarda token opaco no banco e "revogar é apagar a linha".
- Beatriz concordou, acrescentando que é oficial do Laravel e "menos uma dependência de terceiro". Fechado por Rafael: "REST, /api/v1, Sanctum com um token por dispositivo".

Versão única do motivo nas fontes: revogação simples e menos dependência. Sem divergência.

## Alternativas

- JWT (`tymon/jwt-auth`): descartada pelo motivo acima. Nunca entrou no código (o `composer.json` não o tem; `4381c6b` só adiciona `laravel/sanctum`).
- JWT com blacklist em cache / token curto com refresh: citada e rejeitada como "reinventar sessão".
- OAuth2/Passport e outros: não aparecem. Needs Input se foram considerados.

## Pontos em aberto (Needs Input)

- **Expiração de token**: `config/sanctum.php` tem `'expiration' => null` e a coluna `expires_at` existe desde `40d1dc9`, mas nenhuma fonte diz se tokens devem expirar. Pacientes ficam logados indefinidamente por dispositivo. Falta saber se isso foi escolha ou omissão. A coluna veio num commit de upgrade, não de decisão.
- Rotação, limite de tokens por paciente, revogação pela clínica (o argumento original da Juliana): não há endpoint nem rotina de revogação em `routes/api.php`. Falta saber se a revogação é feita direto no banco.
- Throttle (`throttle:api` em `app/Http/Kernel.php`): sem discussão.
- Login por e-mail e senha do paciente, com `clinica` no corpo: a escolha do slug no login tem rastro (2021-02-18, abaixo), mas não o motivo de e-mail+senha.

## Relação com tenancy (rastro de 2021-02-18 e 2022; tratar como decisão à parte)

Em 2021-02-18 Rafael decidiu que `personal_access_tokens` fica no schema da clínica, e o app manda o slug no login e o header `X-Clinica` (Beatriz perguntou porque "o paciente loga antes de a gente saber a clínica"). Isso foi implementado em `e75f608` (`DefinirSchemaTenant` com fallback para o header) e testado em `4f09b9c`. Com a unificação do schema (`827b1b7`, 2022-06-28), o header virou `IdentificarTenantPorCabecalho`; em `9356b12` (2022-07-12, Beatriz) o tenant passou a vir do dono do token (`IdentificarTenant`), e o header foi removido. A ata de 2022-05-20 já previa "tenant do token, na API" e atribuiu o ajuste à Beatriz (prazo 2022-06-10; o commit só saiu em 07-12). Por que houve uma versão intermediária por header: Needs Input. Avaliação: isso é faceta do ADR de TENANCY (score abaixo do corte como decisão isolada; ver relatório). Não gerar arquivo próprio; citar lá.

## Why This Might Deserve an ADR (3 Es)

- **Estrutural**: sim (modelo de identidade e revogação de todos os clientes da API).
- **Evidente**: sim; foi decisão contra uma proposta concreta e com motivo.
- **Estável**: sim, 2021 até hoje.
- Pontuação: domínio crítico (autenticação, Step 0 por julgamento) 70 + Escopo 20 + Custo de mudança 20 (tokens de apps instalados teriam de ser reemitidos) + Conhecimento 20 = 130.

## Evidence Found in Codebase

- `app/Http/Controllers/Api/V1/AuthController.php` - emissão do token por dispositivo.
- `routes/api.php` - `auth:sanctum`.
- `config/sanctum.php` - `expiration => null`, guard `web`.
- `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php` - nasceu em `database/migrations/tenant/` em `4381c6b` (tabela dentro do schema da clínica, como decidido em 2021-02-18) e foi movida para `database/migrations/` em `08fab1a` (2022-06-09).
- `tests/Feature/Api/AuthTokenTest.php` - token emitido e 422 para senha ou clínica erradas.

## Questions to Address in ADR (if created)

- Tokens devem expirar? Por que `expiration` ficou `null`?
- Como a clínica revoga o acesso de um paciente na prática?
- Por que e-mail e senha de paciente, e não outro fluxo (OTP, SSO)?

## Related Potential ADRs
- `./api-rest-versionada-na-url.md`
- ADR de TENANCY (identificação do tenant na API; módulo TENANCY).
