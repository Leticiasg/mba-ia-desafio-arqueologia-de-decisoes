# Potential ADR: Isolar cada clínica em um schema próprio do Postgres (decisão histórica, substituída em 2022)

**Module**: HISTORICO
**Category**: Architecture / Security (LGPD)
**Priority**: Must Document (Score: 145)
**Date Identified**: 2026-12-01
**Status no HEAD**: substituída. Não é código vivo. Sucessora: `unificacao-do-banco-com-tenant-id-e-escopo-global.md`.

---

## Janela da decisão

- **Primeiro registro**: 2019-04-02, ata do kickoff técnico (`contexto/atas/2019-04-02-kickoff-tecnico.md`).
- **Último commit que implementa**: `47031f4` (2019-05-17, `tenants:criar`). Sequência: `3b304c1` (2019-05-06, wip), `7a4da6a` (2019-05-08, `search_path` no middleware e migrations separadas), `797ec44` (2019-05-10, `tenants:migrate`), `a9fcba1` (2019-05-14), `47031f4`.
- **Ajustes operacionais depois**: `6d40f5d` (2019-11-05, progresso), `827eee1` (2020-12-02, segue se um schema falhar), `d2bbdab` (2022-04-20, tempo por schema no log). São operação do mecanismo, não novas decisões.
- **Fim**: removida em `827b1b7` (2022-06-28).

## What Was Identified

Cada clínica ganhou um schema `clinica_<slug>` no mesmo banco Postgres, com as mesmas tabelas. O schema `public` ficou só com `tenants` e `users`. Um middleware (`DefinirSchemaTenant`) lia a clínica do usuário logado e trocava o `search_path` da conexão (`app/Tenancy/GerenciadorSchemas.php`). As migrations das tabelas da clínica ficaram em `database/migrations/tenant`, aplicadas por `php artisan tenants:migrate`. Clínica nova entrava por `php artisan tenants:criar`.

O mecanismo viveu cerca de 3 anos (2019-05 a 2022-06) e chegou a 380 schemas.

## Motivo (de onde sai o porquê)

Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3) e `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"). As duas dizem o mesmo:

- Por LGPD (dados de saúde são sensíveis), o advogado da empresa (Dr. Otávio) recomendou isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não exponha pacientes de uma clínica para outra.
- Com schemas separados, "uma consulta esquecida não enxerga outra clínica".

Não há divergência entre as fontes sobre o motivo.

## Alternativas

- **Considerada e descartada na ata de 2019**: banco único com coluna `clinica_id` filtrando nas consultas. Motivo do descarte (ata): basta uma consulta sem o filtro para vazar dados de outra clínica.
- Banco por clínica e Row Level Security só aparecem na reunião de 2022. Não há registro de que tenham sido avaliados em 2019.

## Consequências (só o que as fontes registram)

- O tempo de `tenants:migrate` cresce com o número de clínicas. Postmortem (`docs/postmortems/2022-04-12-deploy-travado.md`): cerca de 60 clínicas em 2020 levavam uns 10 min numa migration parecida; 380 clínicas em 2022 levaram 5h30, com estado misto durante o deploy e erro 500 em todas as clínicas em algum momento.
- Toda tabela nova de clínica precisava ir para `database/migrations/tenant`; se fosse para a pasta comum, a tela quebrava (`docs/ARQUITETURA.md`).
- Tabelas transversais passaram a exigir decisão de schema: `contexto/slack/arquitetura.md` 2020-02-12 ("em qual schema essa tabela ficaria", sobre a tabela `jobs`) e 2021-02-18 (`personal_access_tokens` no schema da clínica, com header `X-Clinica` na API; esse header é detalhe desta decisão e foi removido junto com ela).
- Foi a causa raiz do incidente de 2022-04-12 e motivou a revisão do modelo (ver ADR sucessora).

## Needs Input

- O parecer do advogado não está nas fontes; só o resumo na ata. Falta saber o texto/exigência exata (era recomendação de isolamento forte ou exigência legal?).
- Falta saber qual volume de clínicas se esperava em 2019 e se o custo de migration por schema foi considerado.
- Falta saber por que não se considerou banco por clínica ou RLS em 2019.

## 3 Es

- Estrutural: sim. Evidente: sim (explica o `tenants:migrate`, o incidente e a unificação). Estável: sim (3 anos). Passa.
- Score: base 70 (infraestrutura de domínio crítica: isolamento de dados de saúde) + escopo 25 + custo de mudança 25 + conhecimento do time 25 = 145. Observação: a base 70 é julgamento, a decisão não cai nas 4 categorias do Step 0.

## Evidence Found in Codebase

Arquivos que não existem mais no HEAD, existem no commit anterior à remoção (`827b1b7^`):
- `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`.

Ainda no HEAD (pegadas): `docs/ARQUITETURA.md` (descreve o modelo antigo como se fosse atual; última edição `dd800dc`, 2019-07-03, desatualizado), `database/migrations/2019_05_06_140000_create_tenants_table.php`.

Trecho (`7a4da6a:app/Http/Middleware/DefinirSchemaTenant.php`):
```php
$tenant = Tenant::findOrFail($request->user()->tenant_id);
$this->schemas->usar($tenant);
```

## Related Potential ADRs
- `unificacao-do-banco-com-tenant-id-e-escopo-global.md` (substitui esta).
- Módulo TENANCY (decisão viva sucessora; evitar duplicar).
