# ADR-XXX: Sessão do painel armazenada no Redis em vez de arquivo

**Status:** Proposed
**Data:** 2021-08-10

## Contexto

O painel (login por e-mail e senha da equipe da clínica) usava a sessão padrão do Laravel, em arquivo no disco local da instância (`docs/ARQUITETURA.md`, jul/2019). Em 2021-08-09 foi subida uma segunda instância da aplicação atrás do balanceador (Slack, 2021-08-10 09:12). No dia seguinte surgiu a reclamação de pessoas "deslogadas do nada", e Juliana explicou a causa: a sessão estava em `storage/framework/sessions`, então trocar de instância fazia perder a sessão (2021-08-10 10:46 e 10:47). O mesmo incidente revelou o problema dos anexos em disco local, tratado em outra decisão.

O Redis já existia no ambiente: foi introduzido para a fila de lembretes (`e4cf1d5`, 2020-02-12) e, em produção, roda como ElastiCache desde a migração para a AWS (Slack, 2021-06-07).

## Opções consideradas

1. Manter a sessão em arquivo, com uma única instância (estado provisório: a segunda instância foi retirada às 10:50 e às 10:51 do dia 2021-08-10 "até resolver").
2. Mover a sessão para o Redis já existente (opção adotada).

Needs Input: alternativas avaliadas além dessas (por exemplo, sessão em banco de dados ou afinidade de sessão no balanceador) e por que o Redis foi preferido a elas. As fontes registram apenas "que a gente já tem no ElastiCache".

## Decisão

A sessão do painel passa a ser armazenada no Redis, reaproveitando a conexão já existente, para que a aplicação rode em mais de uma instância sem perder o login ao trocar de instância. Rafael Lima propôs a mudança "no mesmo movimento" da decisão sobre anexos (Slack, 2021-08-10 11:06) e afirmou que a troca usa a conexão que já existe (11:13). O commit `4e96d46` (2021-08-17, Thiago Fonseca) mudou o padrão do driver de sessão em `config/session.php` e em `.env.example`. Em 2021-08-18 08:50, Thiago registrou "sessão no redis, duas instâncias de volta no balanceador".

O mesmo commit também mudou o driver de cache de arquivo para Redis (`config/cache.php`, `.env.example`). Needs Input: o motivo dessa mudança de cache; nenhuma fonte a discute.

## Consequências

Positivas:
- A sessão deixa de depender da instância que a criou, o que permitiu devolver a segunda instância ao balanceador (Slack, 2021-08-18 08:50).
- Não foi preciso nova infraestrutura: a sessão usa a conexão Redis existente (Slack, 2021-08-10 11:13).

Negativas:
- Needs Input: consequências assumidas pelo time na época (por exemplo, o que acontece com as sessões se o Redis reiniciar ou cair, e o tempo de vida da sessão). As fontes não discutem.
- `docs/ARQUITETURA.md` continua descrevendo a sessão em arquivo, desatualizado em relação ao código.

## Evidências

Commits (conferidos com `git cat-file -e`):
- `4e96d46` (2021-08-17): sessões (e cache) no Redis.
- `e4cf1d5` (2020-02-12): Redis e worker no docker-compose (Redis já existente).
- `69b2887` (2021-05-11): configuração para rodar atrás do load balancer.

Arquivos (existentes no HEAD):
- `config/session.php`
- `config/cache.php`
- `.env.example`
- `docs/ARQUITETURA.md`

Rastros (de onde sai o porquê):
- `contexto/slack/arquitetura.md`, 2021-08-10 10:40 a 11:13 e 2021-08-18 08:50.
- `docs/ARQUITETURA.md`: estado anterior (sessão em arquivo).
- `docs/postmortems/2022-04-12-deploy-travado.md`: confirma o Redis gerenciado (ElastiCache) para fila e sessões em 2022.

As fontes não divergem quanto ao motivo.

## Notas para o revisor

Datas possíveis dentro da janela da decisão: 2021-08-10 (primeiro registro e decisão no Slack, usada no cabeçalho), 2021-08-17 (commit `4e96d46` que implementa) e 2021-08-18 (confirmação em produção no Slack).

Status proposto: Accepted, pois a configuração vigente no HEAD (`config/session.php`, `.env.example`) mantém o Redis como padrão; a definição final cabe ao time.

Relações propostas (a confirmar):
- Relacionada à ADR de anexos no S3 (mesmo incidente de 2021-08-10; `72295a3`, `1eec607`).
- Relacionada à ADR de duas instâncias atrás do balanceador e aplicação sem estado local, e à de migração da VPS para a AWS (ElastiCache existente em 2021-06-07).
- Relacionada à ADR de fila Redis com worker dedicado (`e4cf1d5`; origem do Redis no projeto).
- Há ainda a questão, em aberto, de se esta decisão deve ser ADR própria ou ser consolidada com a de INFRA; decisão do time.
