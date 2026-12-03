---
status: Accepted
date: 2021-08-10
relates-to: ADR-010
depends-on: [ADR-005, ADR-009]
---

# ADR-011: Sessão do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - relates to [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md)
  - depends on [ADR-005](ADR-005-lembretes-por-fila-no-redis.md)
  - depends on [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto

A sessão do painel era a padrão do Laravel, gravada em arquivo em `storage/framework/sessions` (`docs/ARQUITETURA.md`).

No mesmo incidente de 2021-08-10 que levou os anexos para o S3 ([ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md)), Thiago notou outra reclamação do dia: "gente sendo deslogada do nada". Juliana explicou que, com a sessão em arquivo, quem trocava de instância perdia a sessão. A segunda instância foi retirada até a correção.

## Opções consideradas

1. **Sessão no Redis.** Era o serviço que já existia no ElastiCache, desde a ida para a AWS ([ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)), para a fila ([ADR-005](ADR-005-lembretes-por-fila-no-redis.md)).
2. Needs Input: se alguma outra opção foi considerada, como sessão no banco ou afinidade de sessão no balanceador. As fontes não citam nenhuma.

## Decisão

Rafael decidiu às 11h06: "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache". E completou: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe".

O commit `4e96d46` (2021-08-17) trocou `SESSION_DRIVER` e também `CACHE_DRIVER` para `redis`. Em 2021-08-18, as duas instâncias voltaram ao balanceador.

Needs Input: por que o cache também mudou para Redis no mesmo commit. O Slack só fala da sessão.

## Consequências

### Positivas

- O usuário não perde a sessão ao cair em outra instância. Por isso as duas instâncias puderam voltar (Slack, 2021-08-18).
- A mudança aproveitou um serviço que já existia, sem infraestrutura nova.

### Negativas

- O Redis passou a guardar fila, sessão e cache. O postmortem de 2022 descreve o ElastiCache como "Redis gerenciado (ElastiCache) para fila e sessões". Needs Input: o que acontece com as sessões se o Redis reiniciar ou ficar fora do ar. As fontes não tratam disso.
- O `docs/ARQUITETURA.md` ainda diz que a sessão fica em arquivo.

## Evidências

- Commits: `4e96d46` (2021-08-17, sessões no Redis; muda `config/session.php`, `config/cache.php` e `.env.example`), `e4cf1d5` (2020-02-12, Redis no compose), `69b2887` (2021-05-11, configuração para o balanceador).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`, `docker-compose.yml`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18), de onde vem o porquê; `docs/postmortems/2022-04-12-deploy-travado.md` (contexto da infraestrutura). As fontes não divergem.
- A data é a da conversa em que a decisão foi tomada. A implementação é `4e96d46` (2021-08-17).
