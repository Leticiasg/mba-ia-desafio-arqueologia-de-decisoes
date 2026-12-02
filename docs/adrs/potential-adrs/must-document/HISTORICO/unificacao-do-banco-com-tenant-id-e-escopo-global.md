# Potential ADR: Unificar as clínicas num schema único com `tenant_id` e escopo global na aplicação

**Module**: HISTORICO (a decisão em si é viva e também pertence a TENANCY; aqui interessa a substituição do modelo antigo)
**Category**: Architecture / Security (LGPD)
**Priority**: Must Document (Score: 145)
**Date Identified**: 2026-12-01
**Substitui**: `schema-por-clinica-no-postgres.md`

---

## Janela da decisão

- **Primeiro registro**: 2022-04-12 (Slack `#arquitetura`, 10:18, incidente do deploy) e 2022-04-14 (`a3612e0`, postmortem, com a ação "Avaliar o modelo de multi-tenancy").
- **Discussão**: e-mail da DPO 2022-05-03/04 (`contexto/emails/2022-05-03-dpo-criptografia.md`); ata de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`) escolhe a opção (d).
- **Último commit que implementa**: `827b1b7` (2022-06-28, remove schema por clínica). Caminho: `396964c` (2022-06-07, escopo global), `e75b0d0` (06-08, `IdentificarTenant`), `08fab1a` (06-09, tabelas no `public` com `tenant_id`), `f60eb60` (06-14, cópia dos dados), `f61f605` (06-21, testes de isolamento), `827b1b7`.
- **Acertos posteriores**: `9356b12` (2022-07-12, API passa a usar o tenant do dono do token e some o header `X-Clinica`), `d7a7363` (2022-08-09, remove `UnificarSchemas` e `MigrarAnexosParaS3`, comandos de uso único).
- **Pré-condição, decisão à parte**: criptografia de `cpf` e `notas_clinicas` com `cpf_hash` (`1be1d22`, `98ff77d`, `1896d92`, `0b019de`, 2022-05-10 a 05-24). Merece ADR própria; aqui só entra como condição.
- Execução em produção: janela de sábado (2022-06-25), concluída segundo Slack 2022-06-27.

## What Was Identified

Todas as tabelas de clínica foram para o schema `public` com coluna `tenant_id` (`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`). A trait `BelongsToTenant` aplica `TenantScope` (global scope do Eloquent) e preenche `tenant_id` na criação. O middleware `IdentificarTenant` guarda o tenant corrente em `TenantContext`. `tenants:migrate` deixou de existir; voltou a ser `php artisan migrate`. A pasta `database/migrations/tenant` acabou (`08fab1a`).

## Motivo (de onde sai o porquê)

**Versão A, ata de 2022-05-20 (fonte primária da decisão):** o motivo é o deploy. Duas falhas que qualquer opção tinha de resolver: (1) o tempo de migration cresce com o número de clínicas (380, previsão de passar de 600 até o fim de 2023); (2) estado misto durante o deploy. Com `tenant_id`, a migration roda uma vez só e o estado misto some. A ata diz explicitamente que a economia de infraestrutura "não foi motivo da escolha" e que Rafael pediu para não vender a mudança como economia. Base: postmortem `docs/postmortems/2022-04-12-deploy-travado.md`.

**Versão B, Slack `#geral` 2023-10-17 (Helena, para apresentação ao conselho):** "a unificação do banco foi pra economizar no RDS". Thiago confirma só que "a conta caiu bastante depois disso"; não confirma que foi o motivo.

As duas versões divergem. A ata é contemporânea da decisão e registra a economia só como "efeito colateral bem-vindo" citado por Thiago (provável instância de RDS menor). A fala de 2023 é retrospectiva e vem de quem não estava na reunião (Helena não consta na ata). Para o ADR, usar a versão A como motivo e a economia como consequência observada, citando a divergência. Não há números de custo nas fontes.

## Alternativas (da ata de 2022-05-20)

- (a) Manter schema por clínica e rodar migrations em paralelo: protótipo de Juliana, 8 processos, de 5h30 para cerca de 50 min. Descartada: só reduz o tempo, o tempo continua crescendo, o estado misto continua, e índices em paralelo podem degradar o banco (Thiago).
- (b) Um banco por clínica: descartada, piora migração e conexões (limite de conexões do RDS já preocupava).
- (c) Schema único com Row Level Security: descartada por conflito com pool de conexões (variável de sessão pode vazar entre requests e jobs) e porque ninguém do time domina RLS. Rafael: pode ser revisitada.
- (d) `tenant_id` + escopo global: escolhida.

## Condições e riscos registrados

- A DPO (e-mail 2022-05-03) condicionou a unificação à criptografia de campos já em produção e dados convertidos; Rafael aceitou em 2022-05-04. Ata: casts em produção desde 17/05, faltava confirmar a conversão em todos os schemas (prazo 2022-05-27, Juliana).
- Risco: SQL cru, `DB::table` e `withoutGlobalScopes` escapam do escopo. Mitigação decidida: testes de isolamento e revisão obrigatória desses usos. Testes entraram em `f61f605` (hoje `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).
- RIPD de 2021 a atualizar pela DPO. Needs Input: não há registro de que foi atualizado.

## Consequências observadas nas fontes

- Bug de fuso nos lembretes (2022-11-08, `81c9949`): Slack `#geral` diz que veio na reescrita do comando de lembretes na unificação de junho.
- Ainda há uso de `tenant_id` manual fora do escopo no HEAD (`app/Console/Commands/EnfileirarLembretes.php` filtra `where('tenant_id', ...)`). Se isso cumpre a "revisão obrigatória" da ata: Needs Input.

## Needs Input

- Plano de volta e resultado do ensaio em cópia de produção (prazo 2022-06-17, Thiago): só há "contagens batendo" no Slack de 2022-06-27. Falta saber tempo medido e plano de volta.
- Confirmação da conversão de dados criptografados em todos os schemas (Juliana, 2022-05-27).
- Se a revisão obrigatória de `DB::table`/`withoutGlobalScopes` virou processo na prática.
- Valor da economia no RDS.
- Motivo da troca do tenant da API no `9356b12` (commit sem corpo; rastros não dizem; provável consequência direta, mas é inferência).

## 3 Es e score

Estrutural, evidente e estável (4 anos até hoje). Score: base 70 + 25 + 25 + 25 = 145.

## Evidence Found in Codebase

- `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php` (HEAD).
- `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php` (HEAD).
- `app/Console/Commands/UnificarSchemas.php` (existe em `d7a7363^`).
- `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` (HEAD).

## Related Potential ADRs
- `schema-por-clinica-no-postgres.md`
- Criptografia de CPF e notas clínicas com `cpf_hash` (a registrar em outro módulo).
