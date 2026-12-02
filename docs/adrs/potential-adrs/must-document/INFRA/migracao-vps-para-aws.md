# Potential ADR: Migração da produção de uma VPS única para a AWS (RDS, ElastiCache, aplicação e worker)

**Module**: INFRA
**Category**: Infraestrutura / hospedagem
**Priority**: Must Document (Score: 135)
**Date Identified**: 2026-12-01

**Janela da decisão**: 2020-02-12 (primeiro registro: Slack, "se um dia a gente for pra lá a gente revê") ou 2021-05-11 (primeiro commit de preparação, `69b2887`) até 2021-06-22 (`3f8c39d`, último commit ligado à nova infra). A migração terminou na sexta 2021-06-04 e a VPS foi desligada em 30/06/2021 (Slack 2021-06-07). **Não há registro da discussão que levou à decisão.**

---

## What Was Identified

Até meados de 2021 a produção rodava numa VPS única (nginx, PHP-FPM, PostgreSQL, cron, Redis e worker no mesmo servidor), com deploy por `scripts/deploy.sh` via SSH. Em junho de 2021 a produção passou para a AWS: banco gerenciado (RDS), Redis gerenciado (ElastiCache), aplicação e worker. O repositório contém só os rastros de código dessa mudança; não há infraestrutura como código, pipeline nem configuração de produção. O que existe na AWS só é conhecido pelo Slack, pelo postmortem e por um e-mail.

Rastros em código: `69b2887` (2021-05-11) deixa a aplicação pronta para rodar atrás de balanceador (`TrustProxies` com `$proxies = '*'` e `HEADER_X_FORWARDED_AWS_ELB`, e `LOG_CHANNEL` de `daily` para `stderr` no `.env.example`); `cad4e26` (2021-06-08, Thiago Fonseca) remove `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf` (os artefatos da VPS, criados em `48fa4b5` e `e4cf1d5`); `d93c79b` (2021-06-15) cria o `scheduler` em contêiner próprio no compose; `3f8c39d` (2021-06-22) adiciona a rota `/health`.

## Why This Might Deserve an ADR

- **Impact**: muda onde e como tudo roda: banco, fila, sessão (depois), armazenamento (depois), deploy, escala.
- **Trade-offs**: sem rastro. Needs Input (ver abaixo).
- **Complexity**: média no código, alta fora dele (e fora do repositório).
- **Team Knowledge**: quem chega precisa saber que produção não é o compose, e que o que descreve a produção não está versionado.
- **Future Implications**: todas as decisões de 2021 em diante (S3, sessão no Redis, 2 instâncias, RDS menor após a unificação de tenancy) assumem a AWS.
- **Temporal Context**: estável desde 2021-06 (5 anos e 5 meses até o HEAD); o Slack ainda cita manutenção do RDS em 2024-02-07.

3 Es: estrutural sim, evidente sim (o motivo ninguém sabe), estável sim. Passa.

## Evidence Found in Codebase

### Key Files
- [`app/Http/Middleware/TrustProxies.php`](../../../../../app/Http/Middleware/TrustProxies.php) - HEAD
- [`.env.example`](../../../../../.env.example) - `LOG_CHANNEL=stderr`, `SESSION_DRIVER=redis`, `AWS_*` (o bloco `AWS_*` aponta para o s3mock local)
- [`docker-compose.yml`](../../../../../docker-compose.yml) - serviços `worker` e `scheduler` (dev)
- `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` - existem em `48fa4b5`/`e4cf1d5`, removidos em `cad4e26`

### Commits (conferidos com `git cat-file -e`, todos na `main`)
- `48fa4b5` (2019-06-25) script de deploy na VPS
- `e4cf1d5` (2020-02-12) redis e worker (conf do supervisor para a VPS)
- `69b2887` (2021-05-11) configuração para rodar atrás do load balancer
- `cad4e26` (2021-06-08) remove script de deploy da VPS
- `d93c79b` (2021-06-15) scheduler em contêiner próprio
- `3f8c39d` (2021-06-22) rota de health check

### Code Evidence
```
// 69b2887: app/Http/Middleware/TrustProxies.php
-    protected $proxies;
+    protected $proxies = '*';
// 40d1dc9 (2023-07-11, upgrade Laravel 10) volta a:  protected $proxies;
```

### Rastros (de onde sai o porquê, e o que eles não dizem)
- `contexto/slack/arquitetura.md` 2020-02-12 10:18-10:19 (Juliana, Rafael): "sqs seria legal mas a gente nem tá na aws" / "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê". Mostra que em fev/2020 a produção não estava na AWS e que ir para lá era uma possibilidade em aberto.
- `contexto/slack/arquitetura.md` 2021-06-07 09:35 (Rafael): "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". É o único registro direto. Não dá motivo.
- `docs/postmortems/2022-04-12-deploy-travado.md`, seção "Contexto da infraestrutura": RDS, duas instâncias atrás de balanceador, worker, ElastiCache, Sentry (estado de abril/2022).
- `contexto/emails/2022-05-03-dpo-criptografia.md`: "o banco na AWS já está com criptografia de disco ativada".
- `docs/ARQUITETURA.md` (julho/2019): descreve a VPS única, `scripts/deploy.sh` e mailhog. **Desatualizado** para produção desde 2021-06.

### Impact Analysis
- Introduced: 2021-05-11 (`69b2887`); concluída 2021-06-04 (Slack).
- Modified: sem commits posteriores de produção no repo; infra de produção não versionada.
- Affects: `TrustProxies`, logging, scripts de deploy (removidos), compose (`scheduler`).

### Divergências e pontos que as fontes contradizem
- `69b2887` trocou `LOG_CHANNEL` para `stderr` no `.env.example`; o mapping cita "log diário (`abd9fdd`)" como observabilidade, o que descreve só o intervalo 2019-08-20 a 2021-05-11. `config/logging.php` mantém `stack` como padrão. O canal real de produção: Needs Input.
- `TrustProxies` foi reduzido a `$proxies;` (null) no upgrade para Laravel 10 (`40d1dc9`), sem menção no commit. O mapping diz que o `TrustProxies` está configurado para o balanceador; no HEAD isso só vale se a produção definir por outro meio. Needs Input: como produção confia no balanceador hoje.
- O mapping diz "Segunda instância ativada em 2021-08-09": confere com Slack 2021-08-10 09:12 ("subi ontem"). Ver o ADR da segunda instância.

## Alternativas (observáveis)
- Em 2020-02-12 a única menção a nuvem foi SQS e a AWS como destino hipotético. Alternativas à AWS (outros provedores, ficar na VPS): Needs Input, sem rastro.

## Questions to Address in ADR (if created)
- Needs Input: por que sair da VPS em 2021? (disco, desempenho, disponibilidade, custo, backup, contratação do Thiago em 2021-06-07?) Nenhuma fonte diz. O Slack mostra a VPS "apertada" à tarde em 2020-02-12 e disco em 85% em 2020-05-06, mas não os liga à migração.
- Needs Input: quem decidiu e quando; houve avaliação de outro provedor?
- Needs Input: custo antes e depois da mudança; produção tem IaC em outro repositório?
- Needs Input: qual é a topologia exata de produção hoje (o repositório não prova).

## Related Potential ADRs
- `duas-instancias-atras-de-balanceador-e-app-stateless.md`
- `redis-como-fila-e-worker-dedicado.md`
- `postgresql-como-banco-de-dados.md`
- ANEXOS (S3) e TENANCY (efeito no tamanho do RDS), analisados em outros módulos.

## Additional Notes
A "decisão" aparece só depois de tomada (Slack 2021-06-07), exatamente o caso que `contexto/LEIA-ME.md` avisa. Mantenha o ADR com status "Needs Input" para o motivo.
