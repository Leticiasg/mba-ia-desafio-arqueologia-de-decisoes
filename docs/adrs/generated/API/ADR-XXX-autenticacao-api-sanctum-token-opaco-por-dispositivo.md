# ADR-XXX: Autenticação da API com Laravel Sanctum (token opaco no banco, um por dispositivo)

**Status:** Proposed
**Date:** 2021-02-17

## Contexto

Em 2021-02-17 o time precisou de uma API para o app do paciente. Até então tudo era Blade, e a API passou a morar no mesmo monolito, em `routes/api.php` (`contexto/slack/arquitetura.md`, 10:02 e 10:03). Era preciso escolher como o app se autentica.

Beatriz Nogueira propôs JWT com `tymon/jwt-auth`, "que eu usava no meu emprego anterior" (10:20). Juliana Prado objetou que JWT stateless é difícil de revogar: o paciente perde o celular, a clínica bloqueia o paciente, e é preciso derrubar o token (10:24).

Needs Input: se havia requisitos de segurança ou de conformidade além da revogação; as fontes não registram.

## Opções consideradas

1. **JWT com `tymon/jwt-auth`.** Proposta inicial de Beatriz. Descartada pelo motivo de revogação. Nunca entrou no código: `4381c6b` só adiciona `laravel/sanctum` ao `composer.json`.
2. **JWT com blacklist em cache ou token curto com refresh.** Contraproposta de Beatriz (10:25). Rafael Lima respondeu: "aí a gente reinventa sessão em cima de jwt" (10:27).
3. **Laravel Sanctum, token opaco guardado no banco.** Proposta de Rafael: "revogar é apagar a linha" (10:27). Beatriz acrescentou que é oficial do Laravel e "menos uma dependência de terceiro" (10:28).

Needs Input: se OAuth2/Passport ou outros mecanismos foram considerados; não aparecem nas fontes.

## Decisão

Rafael fechou em 2021-02-17, 10:30: "REST, /api/v1, Sanctum com um token por dispositivo". Na implementação, o app do paciente faz login com e-mail, senha, slug da clínica e nome opcional do dispositivo. O servidor emite um token opaco Sanctum, registrado em `personal_access_tokens`, e as demais rotas usam `auth:sanctum` (`4381c6b`, `e75f608`, `c1f87bc`, `5d1b376`, `b267361`). Entrou em produção em 2021-03-24 (slack, Beatriz, 10:05).

Motivo nas fontes: revogação simples (Juliana, Rafael) e menos uma dependência de terceiro (Beatriz). As fontes não divergem.

Em 2021-02-18 Rafael decidiu que a tabela de tokens fica no schema da clínica e que o app envia o slug no login (15:20), porque o paciente loga antes de se conhecer a clínica (Beatriz, 15:12). Essa parte evoluiu depois (`08fab1a`, `9356b12`) e pertence à decisão de tenancy; aqui só é citada.

## Consequências

Positivas
- Revogar um acesso é apagar a linha do token (Rafael, 10:27).
- Nenhuma dependência de terceiro além do pacote oficial (Beatriz, 10:28).
- Um token por dispositivo, nomeado pelo app; o padrão do nome é `app`.

Negativas
- Em `config/sanctum.php` a expiração é `null`, então os tokens não expiram. A coluna `expires_at` só chegou em `40d1dc9` (2023-07-11, upgrade para Laravel 10), sem discussão registrada. Needs Input: a ausência de expiração foi escolha ou omissão?
- A revogação pela clínica, que motivou a escolha, não tem endpoint nem rotina em `routes/api.php`. Needs Input: como a clínica revoga o acesso de um paciente na prática (direto no banco?).
- Needs Input: por que e-mail e senha para o paciente, e não outro fluxo; não há rastro do motivo.
- Needs Input: rotação, limite de tokens por paciente e o `throttle:api` não têm discussão nas fontes.

## Evidências

Commits (hashes conferidos com `git cat-file -e`):
- `4381c6b` (2021-03-02): instala o Sanctum
- `e75f608` (2021-03-04): login do paciente por token
- `c1f87bc` (2021-03-09), `5d1b376` (2021-03-11), `b267361` (2021-03-17): rotas em `auth:sanctum`
- `4f09b9c` (2021-03-23): testes da v1
- `40d1dc9` (2023-07-11): migration de `expires_at`

Arquivos:
- `app/Http/Controllers/Api/V1/AuthController.php`
- `routes/api.php`
- `config/sanctum.php`
- `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
- `tests/Feature/Api/AuthTokenTest.php`

Rastros do porquê:
- `contexto/slack/arquitetura.md`, 2021-02-17 10:20 a 10:30 (decisão) e 2021-02-18 15:12 e 15:20 (schema e slug)
- `contexto/slack/arquitetura.md`, 2021-03-24 10:05 (produção)

## Notas

- Datas possíveis: 2021-02-17 (decisão, slack, usada no cabeçalho); 2021-03-04 (`e75f608`, último commit que implementa). A janela da decisão vai de 2021-02-17 a 2021-03-04.
- Status: proponho Accepted (decisão em vigor, com implementação e uso em produção desde 2021-03-24); a decisão final é de quem revisar.
- Relações propostas: relacionada à ADR de API REST versionada na URL (mesma conversa de 2021-02-17, 10:30); relacionada à ADR de tenancy, que trata do slug no login e da identificação do tenant pelo dono do token (`9356b12`, 2022-07-12; ata `contexto/atas/2022-05-20-reuniao-tenancy.md`, que prevê "tenant do token, na API"). Nenhuma proposta de supersessão.
