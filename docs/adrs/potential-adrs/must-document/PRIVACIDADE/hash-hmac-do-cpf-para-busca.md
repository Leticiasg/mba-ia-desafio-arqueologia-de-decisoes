# Potential ADR: Hash HMAC-SHA256 do CPF (`cpf_hash`) para busca e unicidade

**Module**: PRIVACIDADE
**Category**: Security / Architecture
**Priority**: Must Document (Score: 110)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: 2022-05-03, e-mail da DPO, item 3 (a sugestão do "hash com chave" vem dela); aceite de Rafael Lima em 2022-05-04.
- **Último commit que implementa**: `0b019de` (2022-05-24, `HashCpfTest`). Código: `98ff77d` (2022-05-12); preenchimento dos dados antigos: `1896d92` (2022-05-17).

## Hashes que sustentam (conferidos com `git cat-file -e`)

| Hash | Data | Autor | Papel |
|---|---|---|---|
| `98ff77d` | 2022-05-12 | Juliana Prado | `HashCpf`, coluna `cpf_hash` (migration), `CPF_HASH_KEY` em `config/app.php` e `.env.example`, busca por CPF no `PacienteController` |
| `1896d92` | 2022-05-17 | Rafael Lima | comando grava `cpf_hash` nos dados antigos |
| `0b019de` | 2022-05-24 | Marcos Teixeira | `tests/Unit/HashCpfTest.php`, `tests/Feature/CriptografiaTest.php` |

## Rastro de onde sai o porquê

- `contexto/emails/2022-05-03-dpo-criptografia.md` (item 3).
- `contexto/atas/2022-05-20-reuniao-tenancy.md` ("coluna `cpf_hash` (HMAC-SHA256 com chave própria) para a busca por CPF").
- Sem discussão no Slack. Mensagem do commit `98ff77d` é só "feat: busca de paciente por cpf com hash".

## Existing ADR Context

Sem ADRs gerados. Depende da decisão de [criptografia de campo](./criptografia-de-campo-cpf-e-notas-clinicas.md), da qual é consequência direta.

---

## What Was Identified

Como `cpf` fica cifrado, a busca é feita numa coluna paralela `cpf_hash` (`string(64)`, indexada), calculada por `HashCpf::gerar()` com `hash_hmac('sha256', <só dígitos>, config('app.cpf_hash_key'))`. A chave é `CPF_HASH_KEY`, separada da `APP_KEY`. O hash é recalculado no evento `saving` do model quando `cpf` muda. É usado na busca por CPF da recepção e na checagem de CPF duplicado no cadastro (`PacienteController`).

A normalização (remover não dígitos) está dentro do `HashCpf`, então "529.982.247-25" e "52998224725" geram o mesmo hash. A validação de dígitos do CPF é outra coisa (`App\Rules\Cpf`, commit `3c1ddda`, 2022-02-15, anterior e não relacionada à privacidade).

## Motivo (por fonte)

- **E-mail da DPO**: a recepção busca por CPF "o tempo todo"; CPF cifrado não é pesquisável; sugere um hash com chave secreta, determinístico, irreversível, com chave guardada separada do banco, como a de criptografia.
- **Ata 2022-05-20**: registra como parte da condição, sem justificativa nova.
- Não há divergência entre as fontes.

## Alternativas

- Nenhuma comparada nas fontes. A solução veio pronta da DPO.
- Observável: em 2023 houve um PoC de busca com Scout/Meilisearch (`a08461f`, revertido em `c99efbb`, 2023-06-06). O `toSearchableArray` desse PoC não incluía `cpf`. Nenhuma fonte diz por quê (experimento curto, sem rastro). **Needs Input**: se a omissão foi proposital por causa da criptografia.
- **Needs Input**: por que HMAC-SHA256 e não outra construção; por que a busca é por igualdade exata sem alternativa de busca parcial por CPF.

## Consequências observáveis

- Busca somente por CPF completo (igualdade). Busca por nome continua em texto claro (`ilike` em `nome`).
- A mesma chave deve existir em todos os ambientes, senão as buscas deixam de achar registros. Em dev há chave fixa em `.env.example` (comentário: "o seed grava o hash do CPF com ela", commit `d1d3c8e`, 2024-08-20), ajuste local de ambiente sem valor de ADR.
- Mudar a chave exige recalcular `cpf_hash` de todos os pacientes (inferência do código; nenhuma fonte trata de rotação). **Needs Input**: onde `CPF_HASH_KEY` de produção é guardada e se há plano de rotação.
- A unicidade de CPF é checada por consulta no controller. O model usa `BelongsToTenant`, então a checagem fica por clínica (escopo global); não há índice único em `cpf_hash` na migration. Não confirmado se um CPF repetido em clínicas diferentes é intencional. **Needs Input**.

## Por que merece um ADR (3 Es)

- Estrutural sim (define como se busca paciente), evidente sim (quem mexer em busca ou importação de pacientes precisa saber), estável sim (sem mudança desde 2022-05).
- Score: base 70 + escopo 10 + custo de mudança 15 + conhecimento do time 15 = 110. Poderia ser fundido ao ADR de criptografia; mantido separado porque o motivo, a chave e as consequências são distintos.

## Evidence Found in Codebase

- [`app/Criptografia/HashCpf.php`](../../../../../app/Criptografia/HashCpf.php) - `hash_hmac('sha256', $digitos, config('app.cpf_hash_key'))`
- [`app/Models/Paciente.php`](../../../../../app/Models/Paciente.php) - hook `saving`
- [`app/Http/Controllers/PacienteController.php`](../../../../../app/Http/Controllers/PacienteController.php) - `busca()` e checagem de duplicidade
- [`config/app.php`](../../../../../config/app.php) - `'cpf_hash_key' => env('CPF_HASH_KEY')`
- [`database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`](../../../../../database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php)
- [`tests/Unit/HashCpfTest.php`](../../../../../tests/Unit/HashCpfTest.php)

### Impact Analysis
- Introduzido 2022-05-12; sem alterações funcionais depois.

## Questions to Address in ADR (if created)

- Por que HMAC-SHA256? Alternativas avaliadas? (Needs Input)
- Onde fica `CPF_HASH_KEY` em produção e como seria rotacionada? (Needs Input)
- Unicidade global ou por clínica é intencional? (Needs Input)

## Related Potential ADRs
- [Criptografia de campo](./criptografia-de-campo-cpf-e-notas-clinicas.md)
