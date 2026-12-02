# ADR-XXX: Isolamento dos dados de cada clínica em um schema próprio do Postgres

**Status:** Proposed (proposta de status final na nota no fim)
**Data:** 2019-04-02

## Contexto

O Horalis foi planejado em 2019 como um sistema para clínicas guardarem agenda e cadastro de pacientes. A ata do kickoff técnico (2019-04-02) registra que o sistema guardaria dados de saúde, tratados como sensíveis pela LGPD. Helena trouxe a orientação do advogado da empresa (Dr. Otávio): isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não exponha pacientes de uma clínica a outra.

O banco já era Postgres (configurado por Rafael) e o prazo do MVP era de três meses, com as três clínicas parceiras em produção no começo de julho de 2019.

Needs Input: o texto do parecer do advogado e se era recomendação ou exigência legal. As fontes só trazem o relato de Helena na ata.

Needs Input: quantas clínicas se esperavam em 2019 e se o custo de migration por schema foi considerado na época. As fontes não dizem.

## Opções consideradas

1. **Um schema por clínica no mesmo banco** (`clinica_<slug>`, com as mesmas tabelas; `public` só com `tenants` e `users`). Escolhida.
2. **Banco único com coluna `clinica_id` em cada tabela**, filtrando nas consultas. Descartada na ata de 2019-04-02: "basta uma consulta sem o filtro para mostrar dados de outra clínica". Com schemas separados, "uma consulta esquecida não enxerga outra clínica".

Banco por clínica e Row Level Security só aparecem nas fontes na reunião de 2022-05-20, ao avaliar a substituição do modelo; não há registro de que tenham sido avaliados em 2019.

Needs Input: se outras alternativas foram consideradas em 2019 além da coluna `clinica_id`.

## Decisão

Isolar cada clínica em um schema próprio do Postgres. A aplicação identifica a clínica pelo usuário logado e aponta para o schema certo a cada requisição. Rafael ficou responsável pelo mecanismo (ata, seções 3 e 4).

Implementação, em cerca de duas semanas: um middleware lê a clínica do usuário logado e troca o `search_path` da conexão; as migrations das tabelas de clínica ficam em pasta separada e são aplicadas schema a schema por um comando; outro comando cria clínica nova e seu schema. Commits em 2019: `3b304c1` (05-06), `7a4da6a` (05-08), `797ec44` (05-10), `a9fcba1` (05-14), `47031f4` (05-17). Ajustes operacionais do comando de migrar: `6d40f5d` (2019-11-05), `827eee1` (2020-12-02) e `d2bbdab` (2022-04-20).

O modelo vigorou até a remoção em `827b1b7` (2022-06-28). Em 2021-02-18, Rafael registrou no Slack que a tabela de tokens da API ficou no schema da clínica e que o app enviava o slug da clínica no login e em um header, para o middleware ajustar o `search_path` antes da autenticação.

## Consequências

Positivas:
- Segundo a ata e o `docs/ARQUITETURA.md`, o isolamento atende à orientação do advogado: dados de clínicas diferentes não ficam na mesma tabela.
- A implementação coube no prazo da ata (middleware e comando de migrar "até 10/05"; comando de migrar rodando em 2019-05-14 segundo o Slack).

Negativas:
- Rafael já previu na ata a necessidade de rodar migrations em todos os schemas e de criar schema para clínica nova.
- O tempo de migration é a soma por schema. Postmortem de 2022-04-12: 380 schemas, cerca de 50 s cada, `tenants:migrate` levou cerca de 5h30. O código novo ficou no ar com parte dos schemas sem migrar e todas as 380 clínicas tiveram erro 500 em algum momento. Em 2020, com cerca de 60 clínicas, uma migration parecida levava cerca de 10 minutos, "e ninguém percebeu a curva".
- O modelo condicionou decisões vizinhas: em 2020-02-12 Rafael citou a dúvida "em qual schema essa tabela ficaria" ao recusar a fila no banco; em 2021-02-18, a API passou a exigir o slug da clínica no login.
- O `docs/ARQUITETURA.md` (última edição `dd800dc`, 2019-07-03) continua descrevendo este modelo como atual.

## Evidências

Commits (conferidos com `git cat-file -e`; todos na `main`): `3b304c1`, `7a4da6a`, `797ec44`, `a9fcba1`, `47031f4`, `6d40f5d`, `827eee1`, `d2bbdab`, `827b1b7` (remoção), `dd800dc` (última edição da ARQUITETURA).

Arquivos (não existem no HEAD; existem em `827b1b7^` na `main`):
- `app/Http/Middleware/DefinirSchemaTenant.php`
- `app/Tenancy/GerenciadorSchemas.php`
- `app/Console/Commands/TenantsMigrate.php`
- `app/Console/Commands/CriarTenant.php`

Arquivo no HEAD: `docs/ARQUITETURA.md`, seção "Banco de dados e clínicas".

Rastros do porquê:
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3 (fonte primária: decisão, alternativa e motivo).
- `docs/ARQUITETURA.md`, seção "Banco de dados e clínicas": repete o mesmo motivo (LGPD, orientação do advogado); não é fonte independente. Não há divergência entre fontes sobre o motivo.
- `contexto/slack/arquitetura.md`, entradas de 2019-05-14, 2020-02-12 e 2021-02-18.
- `docs/postmortems/2022-04-12-deploy-travado.md`.
- `contexto/atas/2022-05-20-reuniao-tenancy.md` (avaliação que levou à substituição).

## Nota (fora do corpo da decisão)

- Data: a janela vai de 2019-04-02 (ata, primeiro registro) a 2019-05-17 (`47031f4`, último commit que implementa). Opções: 2019-04-02 (data em que a ata registra a decisão; usada no cabeçalho) ou 2019-05-17 (conclusão da implementação).
- Status proposto: Superseded, porque o modelo foi removido em `827b1b7` (2022-06-28) e a ata de 2022-05-20 escolheu `tenant_id` com escopo global. A decisão final fica com quem revisar.
- Relação proposta: sucedida pela ADR de unificação em schema único com `tenant_id` (potential ADR `unificacao-em-schema-unico-com-tenant-id-e-escopo-global.md`), com base na ata de 2022-05-20 e no commit `827b1b7`. Número da sucessora ainda não atribuído.
- Os dois potential ADRs de origem (TENANCY e HISTORICO) tratam da mesma decisão e foram fundidos nesta ADR. Eles diferem só no score (135 e 145); não afeta o conteúdo.
