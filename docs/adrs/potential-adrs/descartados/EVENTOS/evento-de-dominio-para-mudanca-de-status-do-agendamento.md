# Potential ADR: Evento de domínio para mudança de status do agendamento (`alterarStatus` + listeners)

**Module**: EVENTOS
**Category**: Architecture (padrão interno de código)
**Priority**: Descartar como ADR própria (Score estimado: ~45/150, abaixo do corte de 75). Ver "Avaliação pelos 3 Es".
**Date Identified**: 2026-12-01
**Janela da decisão**: 2022-10-04 (`8aad4ed`, primeiro registro em qualquer fonte) até 2023-11-14 (`3f24942`, último commit que acrescenta comportamento ao mecanismo). Não há discussão anterior nos rastros.

---

## O que foi identificado

Toda mudança de status do agendamento passa por `Agendamento::alterarStatus()` (`app/Models/Agendamento.php`), que compara com o status anterior, grava e despacha `AgendamentoStatusAlterado` (`app/Events/AgendamentoStatusAlterado.php`, carrega o agendamento e o status anterior). O `EventServiceProvider` liga o evento a dois listeners (`app/Providers/EventServiceProvider.php`): `RegistrarMudancaDeStatus` (só escreve no log) e `AvisarListaEspera` (marca `avisado_em` na lista de espera quando o status vira cancelado; não envia nada, só grava e escreve log). Os listeners não implementam `ShouldQueue`: rodam de forma síncrona na mesma requisição. Os pontos de chamada no HEAD são `app/Http/Controllers/AgendamentoController.php` (painel) e `app/Http/Controllers/Api/V1/AgendamentoController.php` (cancelamento e reagendamento pela API).

Cronologia (git):
- `8aad4ed` (2022-10-04, Marcos Teixeira): cria o evento e `alterarStatus()`, troca `status = ...; save()` nos dois controllers e adiciona teste com `Event::fake` em `tests/Feature/Painel/AgendamentoTest.php`. Mensagem sem motivo.
- `9c5c3ab` (2022-10-06, Marcos Teixeira): primeiro listener (log) e registro no `EventServiceProvider`. Sem motivo.
- `3f24942` (2023-11-14, Juliana Prado): segundo listener (lista de espera) e migration `avisado_em`. Sem motivo no commit.
- Depois disso nenhum commit mexe em `app/Events`, `app/Listeners` ou `EventServiceProvider`. Em `Agendamento.php` só `c068e49` (2025-04-15, "lembrete para agendamento confirmado"), que não trata deste mecanismo. Os demais toques (`97ab0bf` Pint, `40d1dc9` upgrade Laravel 10) são mecânicos.

## Por que (rastros)

**Needs Input.** Nenhuma fonte responde: `contexto/` (slack, atas, e-mail), `docs/ARQUITETURA.md` e `docs/postmortems/` não mencionam evento, listener, observer nem `AgendamentoStatusAlterado` (busca feita por "evento", "event", "listener", "observer"; só aparece "Evento" como cabeçalho de tabela do postmortem, sem relação). O motivo de introduzir eventos em outubro de 2022 não está registrado. Falta saber, com Marcos Teixeira ou Juliana Prado: o que motivou (necessidade de auditoria? lista de espera já planejada em 2022-10? desacoplar controllers?), se Observers do Eloquent ou chamada direta foram considerados, e por que os listeners são síncronos. Não há divergência entre fontes porque só existe a fonte de código/git.

## Alternativas

Needs Input. Nada nas fontes cita alternativa (Observer do Eloquent, chamada direta, listener em fila). Não deduzir.

## Consequências observáveis (só do código)

- Todo caminho que muda status precisa usar `alterarStatus()`; atribuir `status` e dar `save()` direto não dispara o evento. No HEAD, `grep` mostra que só `alterarStatus` altera status nos controllers (a criação usa `'status' => AGENDADO` no `create`, sem evento).
- `AvisarListaEspera` filtra `tenant_id` manualmente (ver TENANCY) e não notifica ninguém: o nome sugere aviso, o código só marca `avisado_em` e registra log. Se isso é intencional ou etapa inacabada: Needs Input.

## Avaliação pelos 3 Es e filtros

- **Estrutural**: fraco. 4 arquivos, um evento, dois listeners, uma chamada no model. Não cruza fronteira de serviço nem define contrato externo.
- **Evidente**: fraco. Quem mexe em agendamento precisa saber que deve usar `alterarStatus()`, mas isso é lido no próprio model. Não há "porquê" difícil de recuperar além da lacuna de motivo acima.
- **Estável**: parcial. Sem alteração desde nov/2023 (cerca de 2 anos), mas o conjunto é pequeno e barato de mudar.
- Pontuação estimada (fora do Step 0: não é infraestrutura, framework, ORM nem protocolo de API): escopo 15 (AGENDA, API, PAINEL, EVENTOS), custo de mudança 5 a 10, conhecimento do time 10 a 15, total em torno de 45. Abaixo de 75, então não vira ADR própria.
- Os listeners em si são regra de negócio/workflow (lista de espera, log): Red Flag 2, não são ADR. `RegistrarMudancaDeStatus` é log, não é decisão arquitetural.

**Veredito**: não é matéria de ADR isolada. Se a equipe quiser registrar, o formato adequado é uma nota curta de convenção ("mudança de status só por `alterarStatus()`") dentro da documentação do módulo AGENDA, ou um ADR de "eventos de domínio síncronos no monólito" apenas se alguém confirmar o motivo (hoje Needs Input). Não há incidente, bug fix ou experimento envolvido: é um padrão de código simples sem rastro de justificativa.

## Evidências

- `app/Models/Agendamento.php` linhas 75-88 (`alterarStatus`)
- `app/Events/AgendamentoStatusAlterado.php`
- `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`
- `app/Providers/EventServiceProvider.php` (mapeamento `$listen`)
- `app/Http/Controllers/AgendamentoController.php` (linha 82), `app/Http/Controllers/Api/V1/AgendamentoController.php` (linhas 75 e 87)
- `tests/Feature/Painel/AgendamentoTest.php` (linhas 69-86)
- Hashes conferidos com `git cat-file -e`: `8aad4ed`, `9c5c3ab`, `3f24942`, `97ab0bf`, `40d1dc9`; `c068e49` citado de `git log`.

## Existing ADR Context

Nenhuma ADR existente (`docs/adrs/generated/` não existe). Relacionado por tema: AGENDA (status do agendamento, `fc66a73`), TENANCY (filtro manual de `tenant_id` no listener), LEMBRETES (`c068e49` trata status confirmado).
