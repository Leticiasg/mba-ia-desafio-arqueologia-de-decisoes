# Potential ADR: Sessão do painel armazenada no Redis (em vez de arquivo)

**Module**: PAINEL (cruza INFRA e ANEXOS)
**Category**: Architecture / Infrastructure
**Priority**: Consider (Score: 75, limítrofe — ver "Pontuação")
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro nas fontes**: 2021-08-10 11:06, `contexto/slack/arquitetura.md` (Rafael: "e no mesmo movimento a sessão vai pro Redis"), minutos depois do relato do incidente (10:40-10:47).
- **Último commit que implementa**: `4e96d46` (2021-08-17, Thiago Fonseca, "feat: sessões no redis").
- **Confirmação em produção**: Slack 2021-08-18 08:50 ("sessão no redis, duas instâncias de volta no balanceador").
- Estado no HEAD: vigente (`config/session.php`: `env('SESSION_DRIVER', 'redis')`; `.env.example`: `SESSION_DRIVER=redis`).

## Existing ADR Context

Nenhum ADR formal existe. **Consolidação recomendada**: o mesmo incidente gerou a decisão "anexos no S3" (módulo ANEXOS; `72295a3`, `1eec607`, `220dd2e`). O mapping já anota "duas decisões distintas no mesmo dia". Avaliar se vale um ADR próprio ou um parágrafo no ADR de ANEXOS/INFRA ("aplicação sem estado local para rodar em mais de uma instância"). Este arquivo fica separado porque o mapping a lista no PAINEL e a escolha (sessão em Redis) é independente do S3.

## What Was Identified

A sessão do painel (guard web, login da equipe) deixou de ficar em arquivo (`storage/framework/sessions`) e passou para o Redis, reaproveitando a conexão já existente (ElastiCache em produção). O gatilho foi a segunda instância da aplicação atrás do balanceador, subida em 2021-08-09: usuários eram deslogados "do nada" porque a sessão em arquivo ficava na instância que a criou.

Contexto git: um único commit, `4e96d46`, trocou o default em `config/session.php` e em `.env.example`. O commit **também** mudou `CACHE_DRIVER` de `file` para `redis` (`config/cache.php`, `.env.example`), mudança que não aparece na discussão do Slack. Desde então `config/session.php` não foi alterada nessa linha.

## Why This Might Deserve an ADR

- **Impacto**: toda requisição autenticada do painel depende do Redis para sessão; se o Redis cai, a equipe é deslogada.
- **Trade-offs visíveis**: aplicação sem estado local (permite várias instâncias) contra dependência do Redis para o login. (Trade-off de disponibilidade é inferência do analista; as fontes não discutem o risco.)
- **Temporal**: estável de 2021 a 2025.

### Os 3 Es
- Estrutural: parcial (muda onde mora estado da aplicação, mas é uma troca de driver).
- Evidente: sim (o "porquê" está só no Slack; `docs/ARQUITETURA.md` ainda diz "sessão em arquivo").
- Estável: sim.

### Pontuação
Estimativas do analista: escopo 20 (toda a sessão do painel, infra), custo de mudança 10 (troca de driver por variável de ambiente), conhecimento 15 (quem opera o ambiente). Total pela fórmula: 45, **abaixo do corte de 75**. Mantido em `consider/` apenas como candidato a consolidação com ANEXOS/INFRA; se o revisor não consolidar, descartar como "ajuste local de configuração".

## Evidence Found in Codebase

### Rastros (de onde sai o porquê)
- `contexto/slack/arquitetura.md`, 2021-08-10:
  - 10:45 Juliana: anexos em disco local; upload numa instância e download na outra.
  - 10:46 Thiago: "gente sendo deslogada do nada".
  - 10:47 Juliana: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão".
  - 10:50 Rafael: tira a segunda instância por enquanto.
  - 11:06 Rafael: "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache".
  - 11:13 Rafael: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe".
  - 2021-08-18 08:50 Thiago: "sessão no redis, duas instâncias de volta no balanceador".
- `docs/ARQUITETURA.md` (jul/2019): "A sessão é a padrão do Laravel, em arquivo". Desatualizado em relação ao código; não é divergência de motivo, só de estado.
- Não há divergência de motivo entre fontes.

### Commits (conferidos com `git cat-file -e`)
- `4e96d46` (2021-08-17) sessão e cache no Redis.
- `e4cf1d5` (2020-02-12) Redis e worker no `docker-compose` (Redis já existia por causa da fila).
- `69b2887` (2021-05-11) configuração para rodar atrás do load balancer.
- `72295a3` (2021-08-10) e `1eec607` (2021-08-11) anexos no S3, mesma causa (outro módulo).

### Arquivos
- No HEAD: `config/session.php`, `config/cache.php`, `.env.example`, `docker-compose.yml`.

## Alternativas
Nenhuma alternativa discutida nas fontes (por exemplo, sessão em banco de dados ou sticky session no balanceador). Needs Input.

## Needs Input
- Alternativas avaliadas e por que o Redis foi preferido a elas: não registrado. Só se sabe que "já tem no ElastiCache".
- Por que o cache (`CACHE_DRIVER`) foi para Redis no mesmo commit? Nenhuma fonte discute.
- Consequências assumidas (deslogar todos se o Redis reiniciar, `SESSION_LIFETIME=120`): não discutidas.
- Se a sessão deve ter ADR próprio ou ser parte do ADR de ANEXOS/INFRA: decisão do time.

## Questions to Address in ADR (if created)
- Qual era a restrição de infra na época (ElastiCache já provisionado, duas instâncias)?
- O que acontece com os usuários numa falha do Redis?

## Related Potential ADRs
- Anexos no S3 com URL temporária (ANEXOS), mesmo incidente.
- Migração VPS para AWS / balanceador (INFRA).
