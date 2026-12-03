---
status: Accepted
date: 2021-06-07
---

# ADR-009: Migração da produção da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07

## Contexto

Desde 2019 a produção rodava numa VPS contratada e administrada pelo Rafael (ata do kickoff). Na mesma máquina ficavam nginx, PHP-FPM, PostgreSQL e o cron. A partir de 2020, também o Redis e o worker. O deploy era feito por `scripts/deploy.sh`.

A AWS aparece antes só de passagem. Em 2020-02-12, ao descartar o SQS, Rafael disse que não ia "abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê". Na mesma conversa, ele contou que o Postgres "já fica apertado na VPS de tarde". Em 2020-05-06, Marcos avisou que o disco da VPS estava em 85%. Nenhuma fonte liga esses fatos à migração.

A decisão só aparece depois de executada. Em 2021-06-07, Rafael registrou no #arquitetura: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".

## Opções consideradas

1. Migrar para a AWS, com banco e Redis gerenciados (RDS e ElastiCache).
2. Needs Input: se ficar na VPS, contratar uma VPS maior ou ir para outro provedor foram opções avaliadas. As fontes não registram nenhuma alternativa.

## Decisão

A produção saiu da VPS única e foi para a AWS:

- o PostgreSQL foi para o RDS;
- o Redis foi para o ElastiCache;
- a aplicação e o worker passaram a rodar lá.

A migração terminou em 2021-06-04. A VPS seria desligada em 2021-06-30.

Needs Input: o motivo da migração, quem decidiu e quando a decisão foi tomada. Nenhuma fonte responde.

## Consequências

### Positivas

- O banco e o Redis viraram serviços gerenciados. Em 2022, a DPO registrou que o banco na AWS já tinha criptografia de disco ativada (e-mail de 2022-05-03).
- A aplicação passou a poder rodar atrás de um balanceador. O commit `69b2887` (2021-05-11) prepara o código para isso, com `TrustProxies` aceitando qualquer proxy, e em 2021-08-09 entrou a segunda instância (Slack, 2021-08-10).

### Negativas

- Rodar com duas instâncias expôs o estado guardado no disco local de cada uma: anexos sumindo e usuários deslogados (Slack, 2021-08-10). Isso levou às decisões de [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md) e [ADR-011](ADR-011-sessao-no-redis.md).
- Os scripts da VPS saíram do repositório em `cad4e26` (2021-06-08), e nada entrou no lugar. O repositório não tem infraestrutura como código nem a pipeline de deploy citada no postmortem de 2022. Needs Input: onde está essa configuração.
- O upgrade `40d1dc9` (2023-07-11) voltou o `TrustProxies` ao padrão, sem proxy confiável. Needs Input: se foi intencional.
- Em 2022, o limite de conexões do RDS aparece como preocupação (ata de 2022-05-20, opção b).
- Needs Input: o custo antes e depois da migração.

## Evidências

- Commits:
  - `69b2887` (2021-05-11, configuração para rodar atrás do load balancer);
  - `cad4e26` (2021-06-08, remove o script de deploy da VPS);
  - `d93c79b` (2021-06-15, scheduler em contêiner próprio);
  - `3f8c39d` (2021-06-22, rota de health check);
  - `40d1dc9` (2023-07-11, `TrustProxies` volta ao padrão).
- Arquivos:
  - `app/Http/Middleware/TrustProxies.php`, `routes/web.php` (rota `/health`) e `docs/ARQUITETURA.md`, que ainda descreve a VPS;
  - `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`, que existiram até `cad4e26`.
- Rastros:
  - `contexto/slack/arquitetura.md` (2020-02-12, 2020-05-06, 2021-06-07, 2021-08-10);
  - `contexto/atas/2019-04-02-kickoff-tecnico.md`;
  - `contexto/emails/2022-05-03-dpo-criptografia.md`;
  - `docs/postmortems/2022-04-12-deploy-travado.md` (contexto da infraestrutura em 2022);
  - `contexto/atas/2022-05-20-reuniao-tenancy.md`.
- A data é a da mensagem que registra a migração, o único registro escrito da decisão. A janela começa em `69b2887` (2021-05-11).
