# Não é matéria de ADR (neste módulo): fuso horário por clínica e `Tenant::agora()`

**Módulo**: AGENDA (a decisão afeta também LEMBRETES e API)
**Veredito**: bug fix / incidente + helper. A parte com cara de decisão (coluna `timezone` por clínica) não tem discussão nas fontes. Se for documentada, deve ir no módulo LEMBRETES ou TENANCY, ligada ao incidente de 2022-11-08.
**Data da identificação**: 2026-12-01
**Janela**: primeiro registro = `9657955` (2019-04-03, `config/app.php` em `America/Sao_Paulo`) e `3b304c1` (2019-05-06, coluna `timezone` default `America/Sao_Paulo` em `database/migrations/2019_05_06_140000_create_tenants_table.php`); último commit que implementa = `e3b2252` (2025-01-21, `Tenant::agora()`), passando por `a00525b` (2022-03-15) e `81c9949` (2022-11-08).

## O que aconteceu, em ordem

1. 2019-04-03 `9657955`: fuso da aplicação em São Paulo.
2. 2019-05-06 `3b304c1`: tabela `tenants` já nasce com `timezone`. Nenhuma ata ou mensagem explica por que por clínica (todas as parceiras citadas são de SP).
3. 2022-03-15 `a00525b` (Beatriz Nogueira): API de horários livres passa a ignorar horários já passados usando o fuso da clínica.
4. 2022-11-08 `81c9949` (Juliana Prado): lembretes saindo 3 h adiantados porque a consulta usava `now()` do Postgres (UTC) contra horários gravados em horário de Brasília. Correção: "o 'agora' é calculado em PHP no fuso de cada clínica antes de comparar", teste com relógio fixo (`contexto/slack/geral.md`, 2022-11-08 21:12 a 23:41). O bug veio com a reescrita do comando na unificação de junho (mesma conversa, 21:55).
5. 2025-01-21 `e3b2252`: `Tenant::agora()` centraliza `CarbonImmutable::now($this->timezone)` (antes espalhado em controllers e comando).

## Por que não é ADR aqui

Incidente e correção localizada (o bug); o helper é conveniência. Em `tenants.timezone` há uma decisão de modelo de dados, mas nenhum rastro de motivo ou alternativa.

## Hashes (conferidos com `git cat-file -e`)

`9657955`, `3b304c1`, `a00525b`, `81c9949`, `e3b2252`.

## Arquivos

[`app/Models/Tenant.php`](../../../../../app/Models/Tenant.php), [`app/Console/Commands/EnfileirarLembretes.php`](../../../../../app/Console/Commands/EnfileirarLembretes.php), [`tests/Feature/Lembretes/EnfileirarLembretesTest.php`](../../../../../tests/Feature/Lembretes/EnfileirarLembretesTest.php), `app/Http/Controllers/Api/V1/HorarioController.php`.

## Rastros

`contexto/slack/geral.md` (2022-11-08): é a única fonte do porquê da correção (causa e solução), não do porquê do fuso por clínica.

## Needs Input

- Por que fuso por clínica e não um fuso global da aplicação? Há clínicas fora de `America/Sao_Paulo` em produção? As fontes não respondem.
- Os horários são gravados sem fuso (horário local da clínica, como diz o Slack). Foi escolha consciente? Não há registro.
