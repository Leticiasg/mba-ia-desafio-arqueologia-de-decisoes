---
status: Accepted
date: 2022-05-20
supersedes: ADR-003
depends-on: ADR-012
---

# ADR-013: Schema único com `tenant_id` e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:**
  - supersedes [ADR-003](ADR-003-um-schema-por-clinica.md)
  - depends on [ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md)

## Contexto

Desde 2019, cada clínica tinha um schema próprio, e as migrations rodavam schema a schema pelo `tenants:migrate` ([ADR-003](ADR-003-um-schema-por-clinica.md)). Em 2022-04-12, a release 2.14 criou uma coluna em `agendamentos`. O comando levou cerca de 5h30 para passar pelos 380 schemas, a uns 50 segundos cada. Nesse meio-tempo o código novo já estava no ar, e as clínicas ainda não migradas tiveram erro 500. O postmortem registrou como ação "Avaliar o modelo de multi-tenancy".

A reunião de 2022-05-20 cumpriu essa ação. Rafael abriu lembrando os dois problemas que qualquer opção precisava resolver:

- o tempo de migration cresce com o número de clínicas: eram 380, e a previsão comercial era passar de 600 até o fim de 2023;
- durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo.

A DPO já tinha avisado, em 2022-05-03, que, na recomendação dela, CPF e notas clínicas deviam ser criptografados antes de juntar os dados ([ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md)).

## Opções consideradas

Todas estão na ata de 2022-05-20.

1. **Manter um schema por clínica, rodando as migrations em paralelo.** Juliana mostrou um protótipo: com 8 processos, o tempo cairia de 5h30 para cerca de 50 minutos. Foi descartada porque só reduz o tempo. O tempo continua crescendo com as clínicas, o estado misto continua existindo e o paralelismo tem como limite a carga que o banco aguenta no horário de uso. Thiago lembrou ainda que criar índices em paralelo em tabelas grandes pode derrubar o desempenho para todos.
2. **Um banco por clínica.** Thiago levantou por completude. Foi descartada porque piora a migração e complica a gestão de conexões, e o limite de conexões do RDS já era uma preocupação.
3. **Schema único com Row Level Security do PostgreSQL.** Trazida pela Beatriz. Foi descartada por conflitar com o pool de conexões: uma requisição poderia herdar a clínica da anterior. Além disso, ninguém do time dominava RLS. Rafael registrou que a ideia pode ser revisitada se o time ganhar experiência.
4. **Schema único com coluna `tenant_id` e escopo global na aplicação.** Proposta do Rafael e do Marcos.

## Decisão

Opção 4. Na prática:

- todas as tabelas de clínica passam a ter `tenant_id`;
- a trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação;
- um middleware identifica a clínica do usuário logado, ou do token na API, e guarda o tenant da requisição;
- o `tenants:migrate` deixa de existir, e volta a valer o `php artisan migrate` de sempre.

### Por que, e a divergência entre as fontes

Duas fontes dão motivos diferentes para a decisão.

- **Ata de 2022-05-20.** O motivo é o deploy. A migration roda uma vez só, qualquer que seja o número de clínicas, e o estado misto desaparece: "ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém". A ata cita a economia em RDS que o Thiago levantou, mas diz que ela "não foi motivo da escolha". Diz também que o Rafael pediu para não vender a mudança internamente como economia, "porque o motivo é o deploy".
- **#geral, 2023-10-17.** Helena, montando uma apresentação para o conselho, escreve que "a unificação do banco foi pra economizar no RDS". Thiago responde que "a conta caiu bastante depois disso". Isso indica que a conta caiu, mas não diz que esse foi o motivo.

**Esta ADR adota a ata de 2022-05-20.** Ela foi escrita no dia da decisão, por quem participou dela, e trata a economia expressamente como efeito colateral. A mensagem de 2023 veio mais de um ano depois, e a ata não lista a Helena entre os participantes.

Isso não quer dizer que a Helena estivesse longe do assunto. O e-mail da DPO de 2022-05-03 foi enviado ao Rafael e à Helena e agradece pela "explicação na call de ontem". Naquele momento a equipe ainda estava "avaliando" a mudança, e o Rafael, ao repassar a resposta ao time técnico (a Helena não está entre os destinatários), disse que levaria o tema para a reunião do dia 20. O e-mail trata da proteção dos dados e não fala em economia.

Needs Input: o que a Helena ouviu na call de 2022-05-02 sobre o motivo da mudança. Nenhuma fonte conta.

### Condições e mitigações registradas na ata

- **Antes de unificar:** a criptografia de campo pedida pela DPO precisava estar em produção, com os dados existentes convertidos em todos os schemas. Na data da ata, faltava confirmar a conversão, com prazo em 2022-05-27. Needs Input: se foi confirmada.
- **Para o risco de vazamento:** testes de isolamento entre clínicas e revisão obrigatória de qualquer `withoutGlobalScopes` ou `DB::table`.
- **Depois:** avisar a DPO para atualizar o RIPD.

### Execução

- 2022-06-07 a 2022-06-28: escopo global (`396964c`), middleware `IdentificarTenant` (`e75b0d0`), tabelas no `public` com `tenant_id` (`08fab1a`), comando de cópia dos schemas (`f60eb60`), testes de isolamento (`f61f605`) e remoção do schema por clínica (`827b1b7`).
- 2022-06-25, sábado: janela de migração. Na segunda, 2022-06-27, Thiago avisou que ela terminou com "contagens batendo em todas as tabelas" (Slack).
- 2022-07-12: a API passou a identificar a clínica pelo dono do token (`9356b12`).

## Consequências

### Positivas

- A migration roda uma vez só e o deploy não tem mais estado misto (ata).
- Em 2023-10-17, Thiago disse que "a conta caiu bastante depois disso", sem dar números.

### Negativas

- A separação física entre clínicas deixou de existir. O isolamento passou a depender do escopo global e dos testes. A ata já apontava o risco de SQL cru, `DB::table` ou `withoutGlobalScopes` escaparem do filtro.
- O filtro só age quando há uma clínica definida (`TenantScope`). Sem ela, como no worker e nos comandos, a consulta não é filtrada.
- Os tokens do app não eram copiados. O comando avisava que "os pacientes vão precisar entrar de novo" (`f60eb60`).
- Na reescrita do comando de lembretes durante a unificação, entrou um erro de fuso que só apareceu em 2022-11-08, com lembretes saindo 3 horas adiantados (#geral). A correção veio em `81c9949`.
- Needs Input: se a revisão de `DB::table` e `withoutGlobalScopes` e a atualização do RIPD aconteceram. Nenhuma fonte confirma.
- Needs Input: a ata diz que "os jobs carregam o `tenant_id` no payload". O job já levava o `tenantId` desde `2fb26b9` (2020-02-13), e `827b1b7` o retirou. No HEAD, ele recebe só o id do agendamento. As fontes não dizem por quê.
- Needs Input: o custo do RDS antes e depois. Nenhuma fonte dá números.

## Evidências

- Commits:
  - `a3612e0` (2022-04-14, postmortem);
  - `396964c` (2022-06-07, escopo global);
  - `e75b0d0` (2022-06-08, middleware);
  - `08fab1a` (2022-06-09, tabelas com `tenant_id`);
  - `f60eb60` (2022-06-14, comando de cópia);
  - `f61f605` (2022-06-21, testes de isolamento);
  - `827b1b7` (2022-06-28, remove o schema por clínica);
  - `9356b12` (2022-07-12, tenant pelo dono do token);
  - `d7a7363` (2022-08-09, remove os comandos de migração já executados).
- Arquivos:
  - `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`;
  - `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`;
  - `app/Jobs/EnviarLembreteAgendamento.php`;
  - `app/Console/Commands/UnificarSchemas.php`, que existiu de `f60eb60` até `d7a7363`.
- Rastros:
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (opções, decisão, motivo e condições);
  - `docs/postmortems/2022-04-12-deploy-travado.md`;
  - `contexto/emails/2022-05-03-dpo-criptografia.md`;
  - `contexto/slack/arquitetura.md` (2022-06-27);
  - `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
- A data é a da ata que escolheu a opção 4. A implementação vai até `827b1b7` (2022-06-28).
