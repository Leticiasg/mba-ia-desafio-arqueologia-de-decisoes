# Não é matéria de ADR: agendamentos do mesmo profissional não podem se sobrepor

**Módulo**: AGENDA
**Veredito**: regra de negócio (Red Flag 2), não decisão arquitetural. Registrado para que ninguém precise reabrir a análise.
**Data da identificação**: 2026-12-01
**Janela**: primeiro registro no código = `0c9512e` (2019-04-23); regra citada em doc = `dd800dc` (2019-07-03, `docs/ARQUITETURA.md`); último commit que a implementa/propaga = `e3b2252` (2025-01-21, vira `Disponibilidade::conflita()`), com `7be0a67` (2021-04-06) levando o conflito à API como HTTP 409 e `8cd4f7d` (2025-02-18).

## O que é

Ao criar agendamento, o sistema recusa se existir outro agendamento não cancelado do mesmo profissional com `inicio < fim_novo` e `fim > inicio_novo`. Nasceu inline no controller em `0c9512e` ("agenda do dia funcionando + criar agendamento"), sem nome de método. Está hoje em [`app/Agenda/Disponibilidade.php`](../../../../../app/Agenda/Disponibilidade.php) (`conflita()`), usado por `app/Http/Controllers/AgendamentoController.php` e `app/Http/Controllers/Api/V1/AgendamentoController.php`.

## Por que não é ADR

- Descreve um invariante do negócio (um profissional atende um paciente por vez), não uma escolha entre alternativas técnicas.
- Falha o critério de estrutural: é uma consulta de 4 linhas; o que tem peso estrutural é onde a regra mora (ver `consider/AGENDA/servico-de-dominio-disponibilidade.md`).
- Não há banco impondo isso (nenhuma constraint de exclusão encontrada em `database/migrations/2019_04_18_171000_create_agendamentos_table.php`; checagem só na aplicação). Isso é um fato do código, não uma decisão documentada.

## Hashes (conferidos com `git cat-file -e`)

`0c9512e`, `dd800dc`, `7be0a67`, `e3b2252`, `8cd4f7d`.

## Rastros

- `docs/ARQUITETURA.md`, seção Agenda: "Não deixamos dois agendamentos do mesmo profissional se sobreporem." Afirma a regra, não o motivo.
- `contexto/atas/2019-04-02-kickoff-tecnico.md`: não menciona sobreposição (só "agenda por profissional, com bloqueio de horários").

## Needs Input

- Por que a garantia é só na aplicação e não por constraint no Postgres (concorrência entre dois cliques/requisições)? As fontes não discutem. Se esse risco importa, é a pergunta que poderia render um ADR, mas ela depende de alguém confirmar que a escolha foi consciente.
