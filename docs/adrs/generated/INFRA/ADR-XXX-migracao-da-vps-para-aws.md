# ADR-XXX: Migração da produção de uma VPS única para a AWS

**Status:** Proposed
**Data:** 2021-06-07

## Contexto

Desde o início do projeto a hospedagem era uma VPS contratada por Rafael Lima, que cuidava do servidor e dos backups (ata do kickoff, 2019-04-02). Nela rodavam nginx, PHP-FPM, PostgreSQL, cron, e, a partir de 2020-02-12, Redis e worker. O deploy era feito por `scripts/deploy.sh`.

Em 2020-02-12 a AWS aparece apenas como possibilidade em aberto: "sqs seria legal mas a gente nem tá na aws" e "se um dia a gente for pra lá a gente revê" (Slack). Na mesma conversa, Rafael diz que o Postgres "já fica apertado na VPS de tarde". Em 2020-05-06, Marcos Teixeira registra o disco da VPS a 85%. Nenhuma fonte liga esses relatos à migração.

Em 2021-06-07 Rafael registra no Slack que a migração "terminou na sexta" (2021-06-04): RDS, ElastiCache, aplicação e worker na AWS, com a VPS desligando em 30/06/2021. A decisão só aparece nas fontes depois de tomada.

Needs Input: por que sair da VPS em 2021 (disco, desempenho, disponibilidade, custo, backup, outro fator).
Needs Input: quem decidiu, quando decidiu e se outro provedor ou uma VPS maior foi avaliado.

## Opções consideradas

1. Migrar para a AWS, com banco gerenciado (RDS), Redis gerenciado (ElastiCache), aplicação e worker. É o que as fontes mostram que foi feito.
2. Permanecer na VPS única. Needs Input: nenhuma fonte registra essa opção como avaliada.
3. Outro provedor. Needs Input: nenhuma fonte registra essa opção como avaliada.

## Decisão

A produção passou da VPS única para a AWS: PostgreSQL no RDS, Redis no ElastiCache, aplicação e worker em contêineres atrás de balanceador. A migração terminou em 2021-06-04, e a VPS foi desligada em 30/06/2021.

O motivo não consta nas fontes. Needs Input: motivo, responsável e data em que a decisão foi tomada.

## Consequências

Positivas:
- O banco e o Redis passam a ser serviços gerenciados.
- O código passa a rodar atrás de balanceador: `69b2887` ajusta `TrustProxies` e o `LOG_CHANNEL` para `stderr`. A segunda instância é ativada em 2021-08-09 (Slack, 2021-08-10 09:12), o que leva depois aos anexos no S3 e à sessão no Redis (Slack, 2021-08-10), tratados em outros registros.
- Em 2022-05-03 a DPO registra que o banco na AWS já tinha criptografia de disco ativada.

Negativas:
- Os artefatos da VPS (`scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`) foram removidos em `cad4e26`. O repositório não contém infraestrutura como código, pipeline nem configuração de produção; o que existe na AWS só é conhecido pelo Slack, pelo postmortem e pelo e-mail citados. Needs Input: se há infraestrutura como código em outro repositório.
- `docs/ARQUITETURA.md` (julho de 2019) continua descrevendo a VPS.
- O limite de conexões do RDS é citado como preocupação na ata de 2022-05-20.
- Needs Input: custo antes e depois; região, rede e backup; topologia atual de produção.

## Evidências

Commits (conferidos com `git cat-file -e`, todos na `main`):
- `48fa4b5` (2019-06-25): script de deploy e crontab da VPS.
- `e4cf1d5` (2020-02-12): Redis e worker no docker-compose, com configuração de supervisor para a VPS.
- `69b2887` (2021-05-11): `TrustProxies` com `$proxies = '*'` e `LOG_CHANNEL=stderr` no `.env.example`.
- `cad4e26` (2021-06-08): remove os artefatos de deploy da VPS.
- `d93c79b` (2021-06-15): `scheduler` em contêiner próprio no compose.
- `3f8c39d` (2021-06-22): rota de health check.

Arquivos:
- `app/Http/Middleware/TrustProxies.php` (HEAD: `$proxies` sem valor, desde `40d1dc9`, upgrade para Laravel 10, sem menção no commit; Needs Input: como produção confia no balanceador hoje).
- `.env.example` (HEAD: `LOG_CHANNEL=stderr`; Needs Input: canal de log real de produção, já que `69b2887` o troca de `daily` para `stderr`).
- `docker-compose.yml` (HEAD: serviços `worker` e `scheduler`, de desenvolvimento).
- `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` (existem em `cad4e26^`).

Rastros do porquê (e o que não dizem):
- `contexto/atas/2019-04-02-kickoff-tecnico.md`: VPS contratada por Rafael, que cuida de servidor e backups.
- `contexto/slack/arquitetura.md`, 2020-02-12 10:15 a 10:19 e 2020-05-06 14:20: AWS como hipótese; Postgres apertado; disco a 85%. Não são apresentados como motivo.
- `contexto/slack/arquitetura.md`, 2021-06-07 09:35: único registro direto da migração; sem motivo.
- `docs/postmortems/2022-04-12-deploy-travado.md`, seção "Contexto da infraestrutura": RDS, duas instâncias, worker, ElastiCache (estado de abril/2022).
- `contexto/emails/2022-05-03-dpo-criptografia.md` e `contexto/atas/2022-05-20-reuniao-tenancy.md`: criptografia de disco no banco na AWS; limite de conexões do RDS.
- `docs/ARQUITETURA.md`: descreve a VPS, desatualizado para produção desde 2021-06.

## Notas (fora do corpo da decisão)

Data: 2021-06-07 (Slack, único registro direto da decisão já tomada). Outras datas possíveis dentro da janela: 2021-05-11 (`69b2887`, primeiro commit de preparação), 2021-06-04 (conclusão, informada pelo Slack de 2021-06-07), 2021-06-08 (`cad4e26`), 2021-06-22 (`3f8c39d`, último commit ligado à nova infra). A janela vai de 2020-02-12 (primeiro registro, hipótese de ir para a AWS) a 2021-06-22.

Status proposto: Accepted, pois a migração foi concluída e a VPS desligada (Slack 2021-06-07); mantido Proposed enquanto o motivo está em Needs Input.

Relações propostas com outras ADRs, a confirmar: com a ADR da fila Redis com worker dedicado (`e4cf1d5` criou o worker na VPS, depois movido para a AWS); com a da segunda instância atrás de balanceador (Slack 2021-08-10 ativa a segunda instância); com a de anexos no S3 e sessão no Redis (Slack 2021-08-10 cita o ElastiCache); com a de tenancy (ata 2022-05-20 cita o RDS e o limite de conexões). Nenhuma supera esta.

Fontes sem divergência de motivo: não há versão conflitante, apenas ausência de motivo.
