# Potential ADR: Regras de disponibilidade da agenda num serviço de domínio compartilhado (`App\Agenda\Disponibilidade`)

**Módulo**: AGENDA
**Categoria**: Arquitetura (organização de código / regra de negócio compartilhada entre painel e API)
**Prioridade**: Consider (limítrofe, ver "Avaliação pelos 3 Es": pontuação estrita pelo rubric = 40, abaixo de 75; mantido aqui como o único candidato do módulo com peso estrutural)
**Data da identificação**: 2026-12-01
**Janela da decisão**: primeiro registro nas fontes = `e3b2252` (2025-01-21); último commit que a implementa = `8cd4f7d` (2025-02-18). Não há discussão anterior nos rastros (`contexto/` não menciona o assunto).

---

## O que foi identificado

Até janeiro de 2025 a lógica de "o dia está bloqueado?", "o horário está ocupado?" e "quais horários estão livres?" vivia copiada em controllers. O commit `e3b2252` (Camila Rocha, 2025-01-21) extraiu esse trecho do `AgendamentoController` do painel para a classe `app/Agenda/Disponibilidade.php`, com três operações: `horariosLivres()`, `conflita()` e `diaBloqueado()` (feriados de `config/feriados.php` mais tabela `bloqueios`). No mesmo commit nasceu `Tenant::agora()` (data/hora no fuso da clínica). Os testes vieram em `a09664a` (2025-01-23). Em `8cd4f7d` (Beatriz Nogueira, 2025-02-18) o `HorarioController` da API v1 deixou de ter a sua própria cópia (o diff remove cerca de 90 linhas) e passou a chamar o serviço; a API de agendamento também usa `conflita()` (`app/Http/Controllers/Api/V1/AgendamentoController.php`).

Antes disso, o painel e a API tinham cada um a sua cópia do algoritmo (diff de `e3b2252` e `8cd4f7d` mostra o mesmo bloco de `Bloqueio` + `feriados` + varredura de faixas nos dois lados). Isso é fato observável no código; o que não está nas fontes é se foi essa duplicação que motivou a extração.

## Por que talvez mereça um ADR

- **Impacto**: um único ponto decide disponibilidade para painel (`AgendamentoController`, `AgendaController`) e API (`HorarioController`, `AgendamentoController`). Mudar a regra (por exemplo, intervalo entre consultas, antecedência mínima) passa por aqui.
- **Trade-offs visíveis**: `diaBloqueado()` lê `config('feriados.*')` direto, então o serviço depende de config estática (ver `descartados/AGENDA/feriados-em-arquivo-de-config.md`). Dois métodos (`horariosLivres` e `conflita`) implementam a checagem de sobreposição de formas diferentes (varredura em memória versus consulta SQL).
- **Estabilidade**: ~22 meses no HEAD sem alteração relevante (`git log` do arquivo: só `e3b2252`).
- **Evidência para quem chega depois**: a pergunta natural "por que a regra mora em `app/Agenda` e não no model?" não tem resposta nas fontes.

## Avaliação pelos 3 Es

- Estrutural: parcial. Cruza painel e API (4 controllers), mas é uma classe de ~90 linhas, sem mudança de infraestrutura nem de contrato externo.
- Evidente: sim para quem mexe em agenda, mas o "porquê" não está escrito em lugar nenhum.
- Estável: sim (desde 2025-01-21).
- Pontuação estrita: Escopo 15 + Custo de mudança 10 + Conhecimento do time 15 = 40, abaixo do corte de 75. Conclusão honesta: pelo rubric seria descartado; fica como "consider" só porque as demais decisões do módulo são ainda mais fracas e porque a extração tem hash, data e diff claros. Se o time exigir o corte de 75, tratar como **não é matéria de ADR** (refactor de organização de código).

## Evidências no código

### Arquivos
- [`app/Agenda/Disponibilidade.php`](../../../../../app/Agenda/Disponibilidade.php): o serviço (no HEAD).
- [`app/Http/Controllers/AgendamentoController.php`](../../../../../app/Http/Controllers/AgendamentoController.php): `store()` usa `diaBloqueado()` e `conflita()`.
- [`app/Http/Controllers/Api/V1/HorarioController.php`](../../../../../app/Http/Controllers/Api/V1/HorarioController.php): usa `horariosLivres()`.
- [`app/Http/Controllers/Api/V1/AgendamentoController.php`](../../../../../app/Http/Controllers/Api/V1/AgendamentoController.php): usa `conflita()` com `$anterior?->id` (reagendamento).
- [`app/Models/Tenant.php`](../../../../../app/Models/Tenant.php): `agora()`.
- [`tests/Feature/Agenda/DisponibilidadeTest.php`](../../../../../tests/Feature/Agenda/DisponibilidadeTest.php).

### Hashes (conferidos com `git cat-file -e`)
| Hash | Data | Autor | Assunto |
|---|---|---|---|
| `e3b2252` | 2025-01-21 | Camila Rocha | refactor: extrai disponibilidade da agenda para um serviço |
| `a09664a` | 2025-01-23 | Camila Rocha | test: serviço de disponibilidade |
| `8cd4f7d` | 2025-02-18 | Beatriz Nogueira | refactor(api): horários livres usam o serviço de disponibilidade |

### Linha do tempo
- Introduzido: 2025-01-21. Modificado em 3 commits em ~4 semanas; nenhuma alteração depois.
- Mensagens dos commits não trazem corpo: só o título "extrai disponibilidade..." e "horários livres usam o serviço...".

## Rastro de onde sai o porquê

**Nenhum.** `contexto/` (atas, e-mails, Slack) não menciona a extração; `docs/ARQUITETURA.md` (jul/2019) é anterior e não prevê serviço de domínio; `docs/postmortems/` não toca no assunto. O mapping já registra "sem discussão" (`docs/adrs/mapping.md`, módulo AGENDA e lista de lacunas).

## Needs Input

- Qual problema motivou a extração (duplicação painel/API, divergência de comportamento, preparação para testes, outra)? Só Camila Rocha (autora de `e3b2252`) ou Beatriz Nogueira (`8cd4f7d`) podem responder; as fontes não dizem.
- Alternativas consideradas (método no model `Profissional`, trait, action class, deixar como estava): nenhuma registrada.
- Consequências esperadas ou observadas além do que o diff mostra: nenhuma registrada.
- Por que `horariosLivres` e `conflita` usam estratégias diferentes de checagem de sobreposição: não registrado.

## Alternativas (observáveis)

Nenhuma observável nas fontes.

## Perguntas para o ADR (se for criado)

- Qual era o problema concreto antes de `e3b2252`?
- Por que classe de serviço em `app/Agenda` e não método de model?
- Que regras de agenda novas devem entrar aqui e quais ficam nos controllers?

## ADRs potenciais relacionados

- `descartados/AGENDA/agendamento-sem-sobreposicao-por-profissional.md` (regra que o serviço implementa).
- `descartados/AGENDA/feriados-em-arquivo-de-config.md` (dependência de `diaBloqueado`).
- `descartados/AGENDA/fuso-horario-por-clinica-no-agora.md` (`Tenant::agora()` nasce no mesmo commit).

## Notas adicionais

- `docs/ARQUITETURA.md` (2019) previa separar a agenda num microsserviço em 2020. Nada disso aconteceu; o que existe é um serviço de domínio dentro do monólito, quase seis anos depois. Não tratar o serviço como realização dessa intenção: as fontes não ligam as duas coisas.
