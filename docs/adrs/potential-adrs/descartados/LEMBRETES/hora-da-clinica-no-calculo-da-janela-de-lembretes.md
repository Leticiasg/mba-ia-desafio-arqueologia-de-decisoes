# Não é ADR: janela de lembretes calculada no fuso da clínica (correção do bug das 3 horas)

**Module**: LEMBRETES (relaciona com TENANCY)
**Veredito**: bug fix de incidente. Não é ADR.

## Janela e rastros

- **Origem do bug**: `827b1b7` (2022-06-28, "remove schema por clínica") reescreveu o comando com `now()` do Postgres (UTC) contra horários gravados em Brasília.
- **Primeiro registro e fim**: 2022-11-08 21:12 a 23:41 (Slack `geral`); correção `81c9949` (2022-11-08). Hashes conferidos, na `main`.
- **Arquivos (HEAD)**: `app/Console/Commands/EnfileirarLembretes.php`, `app/Models/Tenant.php` (`agora()`), `tests/Feature/Lembretes/EnfileirarLembretesTest.php`.

## O que aconteceu (fontes)

Lembretes saíam 3 h adiantados (24 h virava 27 h; quem reclamou recebeu de madrugada). Hotfix: o "agora" é calculado em PHP no fuso de cada clínica antes de comparar, teste com relógio fixo.

## 3 Es

Corrige um erro de implementação; não escolhe entre alternativas arquiteturais. Se algo merece registro, é a regra "horários de agendamento são gravados no fuso local da clínica", que pertence a AGENDA/TENANCY e não está discutida nas fontes (Needs Input: por que `inicio` é gravado no horário local e não em UTC?).
