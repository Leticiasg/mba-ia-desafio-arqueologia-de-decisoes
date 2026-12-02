# Potential ADR: Unificação em schema único com `tenant_id` e escopo global na aplicação

**Module**: TENANCY
**Category**: Architecture / Security
**Priority**: Must Document (Score: 140; Step 0, infraestrutura de domínio crítica, base 70 + escopo 25 + custo de mudança 20 + conhecimento 25)
**Status provável na ADR formal**: Accepted (supera o ADR de schema por clínica)
**Date Identified**: 2026-12-01
**Janela da decisão**: 2022-04-12 (incidente) / 2022-04-14 (postmortem com a ação "avaliar o modelo de multi-tenancy") até 2022-06-28 (`827b1b7`, último commit que implementa a troca). Acabamentos: `9356b12` (2022-07-12) e `d7a7363` (2022-08-09, remove o comando de cópia já executado). Primeira menção à unificação nas fontes: e-mail da DPO de 2022-05-03, que cita a "call de ontem" (2022-05-02). Escolha formal: ata de 2022-05-20.

---

## Existing ADR Context

Nenhum ADR existente. Supera `isolamento-por-schema-por-clinica-superado.md`. Depende da decisão de criptografia de campo (módulo PRIVACIDADE, `1be1d22`), que foi condição para esta.

## What Was Identified

Todas as clínicas passam a viver nas mesmas tabelas do schema `public`, com coluna `tenant_id`. A trait `BelongsToTenant` registra o `TenantScope` (filtra por `tenant_id`) e preenche `tenant_id` no `creating`. O `TenantContext` (singleton) guarda a clínica corrente. O middleware `IdentificarTenant` (alias `tenant`) a define a partir de `$request->user()->tenant_id` e aborta 401/403. `tenants:migrate` deixou de existir; a migration roda uma vez.

Git, em ordem: `396964c` escopo global (2022-06-07), `e75b0d0` middleware (06-08), `08fab1a` tabelas no `public` com `tenant_id` (06-09), `f60eb60` comando de cópia entre schemas (06-14), `f61f605` testes de isolamento (06-21), `827b1b7` remove o schema por clínica (06-28). Slack `arquitetura` 2022-06-27: "janela de sábado concluída, contagens batendo em todas as tabelas".

Na API, após `827b1b7` o tenant vinha do header `X-Clinica` (`IdentificarTenantPorCabecalho`); `9356b12` (2022-07-12, "fix") trocou para o tenant do dono do token. Isso é refinamento da mesma decisão, não ADR separada (ver "3 Es").

## Rastro do porquê (duas versões, divergentes)

1. **O motivo foi o deploy** (`contexto/atas/2022-05-20-reuniao-tenancy.md` e `docs/postmortems/2022-04-12-deploy-travado.md`): o tempo de migration cresce com o número de clínicas (380 hoje, previsão de mais de 600 até o fim de 2023) e o deploy tem estado misto. Com `tenant_id` a migration roda uma vez e "ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém". Na ata, Thiago cita queda de conexões e RDS menor como "efeito colateral bem-vindo" e registra: "Não foi motivo da escolha"; Rafael pediu para não vender a mudança como economia.
2. **O motivo foi economizar no RDS** (`contexto/slack/geral.md`, 2023-10-17): Helena diz "a unificação do banco foi pra economizar no RDS"; Thiago responde "a conta caiu bastante depois disso". Observação: Thiago confirma a queda de custo, não o motivo. A fonte é uma conversa de 17 meses depois, para um slide do conselho.

A ata (escrita no dia, por quem decidiu) é a fonte mais próxima da decisão; o Slack de 2023 é recordação. Mesmo assim o registro deve guardar as duas, e a ADR não deve afirmar economia como motivo. Needs Input: o valor do RDS antes e depois, que nenhuma fonte traz.

## Alternativas (da ata de 2022-05-20)

- (a) Manter schema por clínica e migrar em paralelo (protótipo de Juliana: 8 processos, de 5h30 para cerca de 50 min). Descartada: só reduz o tempo, o tempo continua crescendo com as clínicas, o estado misto permanece, e índices em paralelo podem derrubar o desempenho.
- (b) Um banco por clínica. Descartada: piora a migração e a gestão de conexões (limite de conexões do RDS já era preocupação).
- (c) Schema único com Row Level Security. Descartada: variável de sessão por request conflita com pool de conexões (risco de herdar a clínica da requisição anterior, inclusive nos jobs) e ninguém do time domina RLS. Rafael registrou que pode ser revisitada.
- (d) Escolhida: `tenant_id` + escopo global.
- Não decidida na ata: manter o isolamento forte que o advogado pediu em 2019. A ata aceita como risco que uma consulta fuja do escopo e lista mitigações.

## Condições e mitigações (da ata e do e-mail da DPO)

- Criptografia de campo (`cpf`, `notas_clinicas`) e `cpf_hash` antes de unificar (e-mail de Paula Mendes, 2022-05-03; resposta de Rafael em 05-04; `1be1d22`, 2022-05-10).
- Testes de isolamento entre clínicas (`f61f605`; `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).
- Revisão obrigatória de `DB::table` e `withoutGlobalScopes` (ata). Needs Input: nenhuma fonte mostra essa revisão acontecendo.
- Atualizar o RIPD (DPO e ata). Needs Input: nenhum rastro de que foi feito.

## Divergências entre fonte e código (candidatas a Needs Input)

- A ata diz que "os jobs carregam o `tenant_id` no payload". No HEAD, `app/Jobs/EnviarLembreteAgendamento.php` recebe só `agendamentoId` e não define `TenantContext`. Como `TenantScope` não filtra quando o contexto está inativo (`app/Tenancy/TenantScope.php`), o job lê sem escopo. Não há fonte dizendo se isso é intencional. `EnfileirarLembretes` e `AvisarListaEspera` filtram `tenant_id` à mão.
- `app/Console/Commands/CriptografarDadosPacientes.php` usa `DB::table`, fora do escopo (comando de conversão pontual; tests/CriptografiaTest também, para ler o texto cifrado).
- O escopo falha aberto: sem tenant ativo, não filtra. As fontes não discutem esse comportamento.
- `docs/ARQUITETURA.md` ainda descreve o modelo antigo.

## Consequências (só das fontes)

- Migration única, sem estado misto (ata). A conversão de 380 schemas foi feita num sábado, com contagens por tabela conferidas (Slack 2022-06-27).
- A separação física deixou de existir; o isolamento passou a depender de código e de testes (ata, DPO).
- Custo menor de RDS: afirmado em 2023 (ver divergência); sem números.

## 3 Es

Estrutural (todos os models de negócio, jobs, API), evidente (a ata existe porque o time sabia que precisaria explicar), estável (HEAD ainda usa, 4 anos). Passa. Os pontos acima ("fail-open", jobs sem contexto) são riscos/dívidas, não decisões; devem entrar como consequências na ADR.

## Evidence Found in Codebase

Hashes conferidos com `git cat-file -e`: `a3612e0` (postmortem), `d2bbdab`, `1be1d22`, `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12`, `d7a7363`.

Caminhos no HEAD: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantContext.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `app/Models/Tenant.php`, `app/Http/Kernel.php` (alias `tenant`), `app/Providers/AppServiceProvider.php` (singleton), `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, `tests/Feature/Tenancy/IdentificarTenantTest.php` (adicionado em `e5cb391`, 2024-09-10).
Só na `main` (removidos): `app/Console/Commands/UnificarSchemas.php` (existe em `f60eb60`), `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (existe em `827b1b7`).

```php
// app/Tenancy/TenantScope.php (HEAD)
if ($contexto->ativo()) {
    $builder->where($model->qualifyColumn('tenant_id'), $contexto->id());
}
```

Impact Analysis: janela de implementação de 3 semanas (2022-06-07 a 06-28); `app/Tenancy/` sofreu depois só um commit de formatação (`97ab0bf`, Pint). Estável desde então.

## Questions to Address in ADR (if created)

- O que o advogado de 2019 achou da mudança, se foi consultado de novo? (Needs Input)
- O escopo ficar inativo sem tenant é intencional? (Needs Input)
- Qual a economia de RDS medida? (Needs Input)
- A revisão de `DB::table`/`withoutGlobalScopes` e o RIPD foram feitos? (Needs Input)

## Related Potential ADRs

- `isolamento-por-schema-por-clinica-superado.md` (superado por este).
- Criptografia de campo + `cpf_hash` (módulo PRIVACIDADE; condição desta decisão).
