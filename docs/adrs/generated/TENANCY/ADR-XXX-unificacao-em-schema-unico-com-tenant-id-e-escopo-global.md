# ADR-XXX: Unificação das clínicas em schema único com `tenant_id` e escopo global na aplicação

**Status:** Proposed
**Data:** 2022-05-20

## Contexto

Desde o kickoff de 2019-04-02, cada clínica vivia em um schema próprio do PostgreSQL (`clinica_<slug>`), com migrations rodadas schema a schema pelo comando `tenants:migrate`. Em 2022-04-12, a release 2.14 exigiu uma coluna nova em `agendamentos`. O `tenants:migrate` levou cerca de 5h30 para percorrer 380 schemas (cerca de 50 s por schema). Enquanto isso, o código novo já estava no ar nas duas instâncias, e as clínicas ainda não migradas receberam erro 500. O postmortem de 2022-04-14 registrou como ação "Avaliar o modelo de multi-tenancy".

A ata de 2022-05-20 (cumprindo essa ação) fixou dois problemas que qualquer opção precisava resolver: (1) o tempo de migration cresce com o número de clínicas (380 então, previsão comercial de passar de 600 até o fim de 2023); (2) o deploy tem estado misto, com parte das clínicas no schema novo e parte no antigo.

A DPO (e-mail de 2022-05-03) informou que unificar não é proibido pela LGPD, mas tira a proteção que vinha da separação física. Condicionou a unificação à criptografia de campo de `cpf` e `notas_clinicas`, com `cpf_hash` para a busca, já em produção e com os dados existentes convertidos. Rafael aceitou em 2022-05-04.

## Opções consideradas

Todas da ata de 2022-05-20.

- **(a) Manter schema por clínica e migrar em paralelo.** Protótipo de Juliana: 8 processos em paralelo reduziriam de 5h30 para cerca de 50 min.
- **(b) Um banco por clínica.** Levantada por Thiago por completude.
- **(c) Schema único com Row Level Security (RLS) do Postgres.** Trazida por Beatriz.
- **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.** Proposta de Rafael e Marcos.

Motivos de descarte registrados na ata:

- (a): só reduz o tempo; o tempo continua crescendo com as clínicas, o estado misto permanece, o paralelismo é limitado pela carga que o banco aguenta em horário de uso, e índices em tabelas grandes em paralelo podem derrubar o desempenho para todos (Thiago).
- (b): piora a migração (380 bancos, cada um com conexão própria) e a gestão de conexões; o limite de conexões do RDS já era preocupação.
- (c): conflita com o pool de conexões (variável de sessão por request ou transação; uma requisição pode herdar a clínica da anterior, e os jobs do worker teriam o mesmo cuidado); e ninguém do time domina RLS. Rafael registrou que a ideia pode ser revisitada se o time ganhar experiência.

## Decisão

Opção (d). Todas as tabelas de clínica passam a viver no schema `public`, com coluna `tenant_id`. Uma trait nos models (`BelongsToTenant`) aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação. Um middleware (`IdentificarTenant`) identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant corrente em `TenantContext`. O `tenants:migrate` deixa de existir e volta a ser `php artisan migrate`.

Motivo segundo a ata de 2022-05-20 (escrita na época, por quem decidiu): o deploy. A migration passa a rodar uma vez só, independentemente do número de clínicas, e o estado misto some ("ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém"). A ata registra que a economia de infraestrutura citada por Thiago (menos conexões e metadados, provável instância de RDS menor) "não foi motivo da escolha" e que Rafael pediu para não vender a mudança internamente como economia.

Motivo segundo o Slack `#geral` de 2023-10-17 (Helena, ao montar apresentação para o conselho): "a unificação do banco foi pra economizar no RDS". Thiago responde "a conta caiu bastante depois disso", o que confirma a queda de custo, mas não afirma que foi o motivo.

As duas versões divergem e este registro não escolhe entre elas.

Condições e mitigações definidas (ata e e-mail da DPO):

- criptografia de campo e `cpf_hash` em produção antes da unificação;
- testes de isolamento entre clínicas;
- revisão obrigatória de qualquer uso de `withoutGlobalScopes` e `DB::table`;
- atualização do RIPD de 2021 pela DPO.

Execução: escopo global (2022-06-07), middleware (06-08), tabelas com `tenant_id` no `public` (06-09), comando de cópia entre schemas (06-14), testes de isolamento (06-21), remoção do schema por clínica (06-28). Conversão em produção na janela de sábado, concluída segundo o Slack de 2022-06-27 ("contagens batendo em todas as tabelas"). Em 2022-07-12 a API passou a usar o tenant do dono do token (`9356b12`).

## Consequências

**Positivas**

- Migration única, sem estado misto, independente do número de clínicas (ata).
- Queda do custo de RDS: afirmada em 2023-10-17 por Thiago ("a conta caiu bastante"), sem números nas fontes.

**Negativas**

- A separação física entre clínicas deixou de existir; o isolamento passou a depender de código e de testes (ata e DPO). A ata discutiu como risco que SQL cru, `DB::table` e `withoutGlobalScopes` escapem do escopo e que aumente o peso dos dados sensíveis em texto claro (mitigado pela criptografia de campo).
- A orientação de 2019 do advogado (isolamento físico por schema, registrada no kickoff de 2019-04-02 e em `docs/ARQUITETURA.md`) não foi mantida.
- Slack `#geral` de 2022-11-08: o bug de fuso nos lembretes (corrigido em `81c9949`) veio, segundo Marcos e Juliana, da reescrita do comando de lembretes feita na unificação de junho.

**Needs Input**

- Needs Input: valor do RDS antes e depois da unificação (nenhuma fonte traz números).
- Needs Input: o advogado de 2019 foi consultado de novo sobre a mudança?
- Needs Input: a revisão obrigatória de `DB::table` e `withoutGlobalScopes` e a atualização do RIPD foram feitas? Nenhuma fonte mostra.
- Needs Input: a ata diz que "os jobs carregam o `tenant_id` no payload", mas no HEAD `app/Jobs/EnviarLembreteAgendamento.php` recebe só o id do agendamento e não define `TenantContext`. Nenhuma fonte diz se isso é intencional.

Também sem registro nas fontes: tempo medido do ensaio em cópia de produção (prazo 2022-06-17, Thiago) e plano de volta; confirmação de que a conversão dos dados criptografados rodou em todos os schemas (prazo 2022-05-27, Juliana); motivo da troca do tenant da API em `9356b12` (commit sem corpo).

## Evidências

Commits (conferidos com `git cat-file -e`):

- `a3612e0` (2022-04-14, postmortem), `d2bbdab` (2022-04-20, log do tempo por schema), `1be1d22` (2022-05-10, criptografia de `cpf` e `notas_clinicas`)
- `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7` (2022-06-07 a 2022-06-28)
- `9356b12` (2022-07-12), `d7a7363` (2022-08-09, remove os comandos de uso único)

Arquivos:

- `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`
- `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
- `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
- `app/Console/Commands/UnificarSchemas.php` (só na main, existe em `f60eb60`; removido em `d7a7363`)

Rastros do porquê:

- `contexto/atas/2022-05-20-reuniao-tenancy.md` (opções, escolha, motivo, riscos, condições)
- `docs/postmortems/2022-04-12-deploy-travado.md` (causa raiz e ação de avaliar o multi-tenancy)
- `contexto/emails/2022-05-03-dpo-criptografia.md` (condições da DPO; resposta de Rafael em 2022-05-04)
- `contexto/slack/arquitetura.md` (2022-04-12; 2022-06-27)
- `contexto/slack/geral.md` (2023-10-17: versão da economia no RDS; 2022-11-08: bug de fuso)
- `contexto/atas/2019-04-02-kickoff-tecnico.md` e `docs/ARQUITETURA.md` (modelo anterior; o `ARQUITETURA.md` ainda descreve o schema por clínica)

## Notas do gerador

**Data.** Escolhida 2022-05-20 (ata que escolhe a opção (d)). Alternativas dentro da janela: 2022-04-12 ou 2022-04-14 (primeiro registro: incidente e postmortem) e 2022-06-28 (`827b1b7`, último commit que implementa).

**Status proposto.** Accepted: a decisão foi executada e segue em uso no HEAD (`app/Tenancy/`). Deixado como Proposed para decisão humana.

**Relações propostas (não decididas).**

- Supera a ADR do isolamento por schema por clínica (decisão de 2019-04-02, kickoff). Evidência: `827b1b7` remove o schema por clínica e a ata de 2022-05-20 substitui o modelo.
- Depende da ADR de criptografia de campo com `cpf_hash` (módulo PRIVACIDADE, `1be1d22`). Evidência: a ata e o e-mail da DPO a fixam como condição.
- A troca do tenant da API para o dono do token (`9356b12`) foi tratada aqui como acerto desta decisão, não como ADR separada.
