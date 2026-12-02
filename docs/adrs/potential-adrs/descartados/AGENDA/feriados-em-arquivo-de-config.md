# Não é matéria de ADR (hoje): feriados em `config/feriados.php`

**Módulo**: AGENDA
**Veredito**: ajuste local / configuração, com um débito observável. Não passa nos 3 Es (estrutural: não; evidente: o porquê não existe nas fontes; estável: o arquivo parou de ser atualizado).
**Data da identificação**: 2026-12-01
**Janela**: primeiro registro = `20ed8e7` (2019-10-16, "feriados bloqueiam a agenda"); último commit que mexe nos dados = `9a30a65` (2020-01-15, "feriados de 2020"). No HEAD o arquivo só foi tocado depois por formatação (`97ab0bf`, 2023-01-10, Pint).

## O que é

`config/feriados.php` tem `fixos` (mês-dia, 8 datas) e `moveis` (datas completas). `Disponibilidade::diaBloqueado()` ([`app/Agenda/Disponibilidade.php`](../../../../../app/Agenda/Disponibilidade.php)) trata qualquer feriado como bloqueio para todos os profissionais de todas as clínicas. A checagem nasceu no `AgendamentoController` em `20ed8e7` e foi movida pelo serviço em `e3b2252` (2025-01-21) e `8cd4f7d` (2025-02-18).

## Fato observável que merece atenção (não é decisão)

A lista `moveis` termina em `2020-06-11`. Nenhum Carnaval, Sexta-Feira Santa ou Corpus Christi depois disso está bloqueado; só os `fixos` continuam valendo. Não achei commit nem discussão que explique a interrupção. Feriados municipais e estaduais não existem no modelo (o fixo `11-02` e `11-15` são nacionais). Isso pode ser descuido ou escolha; as fontes não dizem.

## Por que não é ADR

Config de dados, escopo de um arquivo e um método. Se alguém decidir mudar para tabela por clínica ou biblioteca de calendário, aí sim cabe ADR; hoje não há decisão registrada.

## Hashes (conferidos com `git cat-file -e`)

`20ed8e7`, `9a30a65`, `e3b2252`, `8cd4f7d`, `97ab0bf`.

## Rastros

Nenhum. `contexto/` e `docs/` não falam de feriados (as ocorrências de "feriado" em `contexto/slack/arquitetura.md` e `geral.md` são sobre deploy ou aviso interno).

## Needs Input

- Quem decidiu manter feriados globais em config e por que não por clínica ou tabela?
- A lista de móveis parar em 2020-06-11 foi intencional (alguém assumiu que seria atualizada) ou esquecimento? Há processo anual?
