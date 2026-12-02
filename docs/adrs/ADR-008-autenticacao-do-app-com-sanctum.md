---
status: Accepted
date: 2021-02-17
relates-to: ADR-007
---

# ADR-008: Autenticação do app com Sanctum, um token opaco por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:** relates to [ADR-007](ADR-007-api-rest-versionada-na-url.md)

## Contexto

Com a API do app do paciente decidida ([ADR-007](ADR-007-api-rest-versionada-na-url.md)), faltava escolher como o app se autentica. Na mesma conversa de 2021-02-17, Beatriz propôs JWT com o pacote `tymon/jwt-auth`, que ela usava no emprego anterior.

Juliana levantou o problema: "jwt stateless é chato de revogar. paciente perde o celular, clínica bloqueia o paciente, como derruba o token?"

Needs Input: se havia outros requisitos de segurança além da revogação. As fontes não registram.

## Opções consideradas

1. **JWT com `tymon/jwt-auth`.** Descartada pela dificuldade de revogar.
2. **JWT com blacklist no cache, ou token curto com refresh.** Foi a resposta da Beatriz à objeção. Rafael rebateu: "aí a gente reinventa sessão em cima de jwt".
3. **Laravel Sanctum, com token opaco guardado no banco.** Proposta do Rafael: "o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha". Beatriz concordou: "é oficial do laravel, menos uma dependência de terceiro. topo Sanctum".

Needs Input: se OAuth2, Passport ou outro mecanismo foi considerado. Não aparecem nas fontes.

## Decisão

Sanctum, com um token por dispositivo. Rafael fechou às 10h30: "fechado: REST, /api/v1, Sanctum com um token por dispositivo".

Na implementação (`4381c6b`, `e75f608`), o paciente entra com e-mail, senha e a identificação da clínica. O servidor emite um token do Sanctum, guardado em `personal_access_tokens`, e as rotas da v1 exigem `auth:sanctum`.

O token entrou em produção junto com a v1, em 2021-03-24.

## Consequências

### Positivas

- Revogar o acesso de um dispositivo é apagar a linha do token, que era o motivo da escolha.
- O sistema não ganhou dependência de terceiro além do pacote oficial do Laravel.

### Negativas

- No dia seguinte (2021-02-18), surgiu a dúvida sobre em qual schema ficaria a tabela de tokens, porque o paciente faz login antes de o sistema saber a clínica. A solução foi guardar no schema da clínica e mandar o slug no login e no header `X-Clinica` ([ADR-003](ADR-003-um-schema-por-clinica.md)). Isso mudou em 2022 com o schema único (`9356b12`).
- O `config/sanctum.php` tem `expiration => null`, e a coluna `expires_at` só chegou no upgrade `40d1dc9` (2023-07-11), sem discussão. Needs Input: se a falta de expiração foi uma escolha.
- Needs Input: como a clínica revoga, na prática, o acesso de um paciente. A `routes/api.php` não tem rota para isso, e as fontes não descrevem o procedimento.

## Evidências

- Commits: `4381c6b` (2021-03-02, instala o Sanctum), `e75f608` (2021-03-04, login do paciente por token), `4f09b9c` (2021-03-23, testes da v1), `40d1dc9` (2023-07-11, `expires_at` no upgrade do Laravel 10), `9356b12` (2022-07-12, tenant identificado pelo dono do token).
- Arquivos: `config/sanctum.php`, `routes/api.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `app/Models/Paciente.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-02-18 e 2021-03-24). As fontes não divergem sobre o motivo.
- A data é a da conversa que fechou a decisão. A implementação vai até `e75f608` (2021-03-04).
